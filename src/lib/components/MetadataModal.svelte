<script lang="ts">
    import { onMount, onDestroy } from "svelte";
    import { _, isLoading } from "svelte-i18n";
    import { invoke } from "@tauri-apps/api/core";
    import { loadLibrary } from "$lib/stores/library";
    import { isMobile, registerBackHandler } from "$lib/stores/mobile";
    import {
        modalBackdropTransition,
        responsiveModalInTransition,
        responsiveModalOutTransition,
    } from "$lib/motion";
    import { sheetDragDismiss } from "$lib/actions/sheetDrag";
  import { portal } from "$lib/actions/portal";
    import { getTrackCoverSrc, type Track } from "$lib/api/tauri";
    import { addToast } from "$lib/stores/toast";
    import Icon from "$lib/components/Icon.svelte";

    export let track: Track;
    export let onClose: () => void;

    let editing = false;
    let saving = false;
    let error = "";
    let title = track.title ?? "";
    let artist = track.artist ?? "";
    let album = track.album ?? "";
    const fieldNames = ["AlbumArtist", "Genre", "Year", "TrackNumber", "TrackTotal", "DiscNumber", "DiscTotal", "Composer", "Comment", "Bpm", "Isrc", "Language", "Label", "CatalogNumber", "CopyrightMessage", "ContentGroup", "Lyrics"];
    let fields: Record<string, string> = {};
    let initialFields: Record<string, string> = {};
    let cover: string | null = null;
    let coverPreview = "";
    let removeCover = false;
    const numericFields = ["TrackNumber", "TrackTotal", "DiscNumber", "DiscTotal", "Year", "Bpm"];

    function describeSaveError(value: unknown): string {
        const message = String(value);
        const numeric = message.match(/^(\w+) must be a non-negative number$/);
        if (numeric) return $_('metadata.errors.numeric', { values: { field: translatedKey(numeric[1]) } });
        const unsupported = message.match(/^(\w+) is not supported by this audio format$/);
        if (unsupported) return $_('metadata.errors.unsupported', { values: { field: translatedKey(unsupported[1]) } });
        const known: Record<string, string> = {
            'Track not found': 'notFound',
            'Only local files with direct filesystem access can be edited': 'localOnly',
            'Title, artist and album must not be empty': 'required',
            'These tags match another track in the library': 'duplicate',
            'Cannot create tag for this format': 'format',
            'Cover image exceeds 10 MB': 'coverSize',
            'Invalid cover image': 'invalidCover',
            'Cover must be a JPEG or PNG image': 'coverFormat',
        };
        if (known[message]) return $_(`metadata.errors.${known[message]}`);
        if (message.startsWith('Tags were saved, but')) return $_('metadata.errors.savedButRefreshFailed');
        return $_('metadata.errors.saveFailed');
    }

    function startEditing() {
        fields = Object.fromEntries(fieldNames.map(key => [key, metadata?.[key] ?? (key === "Lyrics" ? metadata?.UnsyncLyrics : "") ?? ""]));
        initialFields = { ...fields };
        editing = true;
    }

    function selectCover(event: Event) {
        const selected = (event.currentTarget as HTMLInputElement).files?.[0];
        if (!selected) return;
        if (selected.size > 10 * 1024 * 1024 || !["image/jpeg", "image/png"].includes(selected.type)) {
            error = $_('metadata.invalidCover');
            return;
        }
        const reader = new FileReader();
        reader.onload = () => {
            coverPreview = String(reader.result);
            cover = coverPreview.split(",")[1];
            removeCover = false;
            error = "";
        };
        reader.readAsDataURL(selected);
    }

    async function saveTags() {
        saving = true;
        error = "";
        try {
            const changedFields = Object.fromEntries(Object.entries(fields).filter(([key, value]) => value !== initialFields[key]));
            for (const key of numericFields) {
                const value = changedFields[key]?.trim();
                if (value && (!/^\d+$/.test(value) || Number(value) > 4294967295)) {
                    error = $_('metadata.errors.numeric', { values: { field: translatedKey(key) } });
                    return;
                }
            }
            await invoke("edit_track_tags", { trackId: track.id, tags: { title, artist, album, fields: changedFields, cover: removeCover ? null : cover, remove_cover: removeCover } });
            await loadLibrary();
            onClose();
        } catch (e) {
            console.error('[Metadata editor] Save failed:', e);
            error = describeSaveError(e);
        } finally {
            saving = false;
        }
    }

    let unregisterBackHandler: (() => void) | null = null;
    let copiedPath = false;

    $: coverSrc = getTrackCoverSrc(track);

    onMount(() => {
        unregisterBackHandler = registerBackHandler(() => {
            onClose();
            return true;
        });
    });

    onDestroy(() => {
        if (unregisterBackHandler) {
            unregisterBackHandler();
            unregisterBackHandler = null;
        }
    });

    async function copyPath() {
        if (!track.path) return;
        try {
            await navigator.clipboard.writeText(track.path);
            copiedPath = true;
            addToast($_('common.copiedToClipboard', { default: 'Path copied to clipboard' }), 'success', 2000);
            setTimeout(() => { copiedPath = false; }, 1500);
        } catch {
            addToast($_('common.copyFailed', { default: 'Failed to copy path' }), 'error');
        }
    }

    // Parse metadata_json into a display-friendly object
    $: metadata = (() => {
        if (!track.metadata_json) return null;
        try {
            return JSON.parse(track.metadata_json) as Record<string, string>;
        } catch {
            return null;
        }
    })();

    // Friendly labels for known keys
    const KEY_LABELS: Record<string, string> = {
        TrackTitle: "Title",
        TrackArtist: "Artist",
        AlbumTitle: "Album",
        AlbumArtist: "Album Artist",
        Composer: "Composer",
        Genre: "Genre",
        TrackNumber: "Track #",
        TrackTotal: "Total Tracks",
        DiscNumber: "Disc #",
        DiscTotal: "Total Discs",
        Year: "Year",
        Bpm: "BPM",
        Isrc: "ISRC",
        Label: "Label",
        CatalogNumber: "Catalog #",
        Comment: "Comment",
        Lyrics: "Lyrics",
        Conductor: "Conductor",
        Language: "Language",
        Publisher: "Publisher",
        EncoderSettings: "Encoder Settings",
    };

    function formatKey(key: string): string {
        return KEY_LABELS[key] ?? key.replace(/([A-Z])/g, " $1").trim();
    }

    function translatedKey(key: string): string {
        const id = `metadata.field.${key}`;
        if ($isLoading) return formatKey(key);
        const result = $_(id, { default: formatKey(key) });
        return result === id ? formatKey(key) : result;
    }

    function handleBackdropClick(e: MouseEvent) {
        if ((e.target as HTMLElement).classList.contains("modal-backdrop")) {
            onClose();
        }
    }

    function handleKeydown(e: KeyboardEvent) {
        if (e.key === "Escape") onClose();
    }
</script>

<svelte:window on:keydown={handleKeydown} />

<!-- svelte-ignore a11y-click-events-have-key-events a11y-no-static-element-interactions -->
<div
    class="modal-backdrop"
    class:mobile-menu-backdrop={$isMobile}
    use:portal
    transition:modalBackdropTransition
    on:click={handleBackdropClick}
>
    <div
        class="modal"
        class:mobile-menu-sheet={$isMobile}
        use:sheetDragDismiss={{ enabled: $isMobile, onClose }}
        in:responsiveModalInTransition
        out:responsiveModalOutTransition
        role="dialog"
        aria-modal="true"
        aria-label="Track metadata"
    >
        {#if $isMobile}
            <div class="sheet-handle-zone" aria-hidden="true">
                <div class="sheet-handle"></div>
            </div>
        {/if}
        <header class="modal-header">
            <div class="cover-thumb">
                {#if coverSrc}
                    <img src={coverSrc} alt={track.album ?? track.title ?? ''} />
                {:else}
                    <Icon name="music" size={22} />
                {/if}
            </div>
            <div class="modal-title">
                <h2>{track.title ?? $_('common.unknownTrack')}</h2>
                <p class="subtitle">
                    {track.artist ?? $_('common.unknownArtist')}{track.album
                        ? " · " + track.album
                        : ""}
                </p>
                {#if track.format || track.bitrate || track.duration}
                    <div class="spec-pills">
                        {#if track.format}
                            <span class="spec-pill">{track.format.toUpperCase()}</span>
                        {/if}
                        {#if track.bitrate}
                            <span class="spec-pill">{track.bitrate} kbps</span>
                        {/if}
                        {#if track.duration}
                            <span class="spec-pill">
                                {Math.floor(track.duration / 60)}:{String(Math.floor(track.duration % 60)).padStart(2, "0")}
                            </span>
                        {/if}
                    </div>
                {/if}
            </div>
            <button class="close-btn" on:click={onClose} aria-label="Close">
                <Icon name="x" size={18} />
            </button>
        </header>

        <div class="modal-body">
            {#if !editing}
                <button class="edit-button" on:click={startEditing}>{$_('metadata.editTags')}</button>
            {:else}
                <form class="tag-form" on:submit|preventDefault={saveTags}>
                    <label>{$_('metadata.editTitle')}<input bind:value={title} required maxlength="512" /></label>
                    <label>{$_('metadata.editArtist')}<input bind:value={artist} required maxlength="512" /></label>
                    <label>{$_('metadata.editAlbum')}<input bind:value={album} required maxlength="512" /></label>
                    {#each fieldNames as key}
                        <label>{translatedKey(key)}
                            {#if key === "Lyrics"}<textarea bind:value={fields[key]} rows="5"></textarea>
                            {:else}<input bind:value={fields[key]} maxlength="512" inputmode={numericFields.includes(key) ? 'numeric' : 'text'} />{/if}
                        </label>
                    {/each}
                    <label>{$_('metadata.coverLabel')}<input type="file" accept="image/jpeg,image/png" on:change={selectCover} /></label>
                    {#if coverPreview && !removeCover}<img class="cover-preview" src={coverPreview} alt={$_('metadata.coverLabel')} />{/if}
                    <label class="cover-remove"><input type="checkbox" bind:checked={removeCover} /> {$_('metadata.removeCover')}</label>
                    {#if error}<p role="alert">{error}</p>{/if}
                    <div class="tag-actions">
                        <button type="button" disabled={saving} on:click={() => editing = false}>{$_('metadata.cancelEdit')}</button>
                        <button type="submit" disabled={saving}>{$_('metadata.saveTags')}</button>
                    </div>
                </form>
            {/if}
            <!-- Core info always shown -->
            {#if track.date_added || track.path}
                <section class="metadata-section">
                    <h3 class="section-label">{$_('metadata.fileInfo')}</h3>
                    <div class="metadata-grid">
                        {#if track.date_added}
                            <div class="metadata-row">
                                <span class="meta-key">{$_('trackList.dateAdded')}</span>
                                <span class="meta-value">
                                    {new Date(track.date_added).toLocaleDateString()}
                                </span>
                            </div>
                        {/if}
                        {#if track.path}
                            <div class="metadata-row file-path-row">
                                <span class="meta-key">{$_('metadata.path')}</span>
                                <div class="path-value-wrap">
                                    <span class="meta-value path">{track.path}</span>
                                    <button
                                        type="button"
                                        class="copy-path-btn"
                                        on:click={copyPath}
                                        title={$_('common.copy', { default: 'Copy path' })}
                                        aria-label={$_('common.copy', { default: 'Copy path' })}
                                    >
                                        <Icon name={copiedPath ? "check" : "copy"} size={14} />
                                    </button>
                                </div>
                            </div>
                        {/if}
                    </div>
                </section>
            {/if}

            <!-- Embedded tags -->
            {#if metadata && Object.keys(metadata).length > 0}
                <section class="metadata-section">
                    <h3 class="section-label">{$_('metadata.embeddedTags')}</h3>
                    <div class="metadata-grid">
                        {#each Object.entries(metadata) as [key, value]}
                            {#if value && key !== "Lyrics"}
                                <div class="metadata-row">
                                    <span class="meta-key">{translatedKey(key)}</span>
                                    <span class="meta-value">{value}</span>
                                </div>
                            {/if}
                        {/each}
                    </div>
                </section>

                <!-- Lyrics shown separately if present -->
                {#if metadata["Lyrics"]}
                    <section class="metadata-section">
                        <h3 class="section-label">{$_('metadata.embeddedLyrics')}</h3>
                        <pre class="lyrics-block">{metadata["Lyrics"]}</pre>
                    </section>
                {/if}
            {:else}
                <div class="no-metadata">
                    <span>{$_('metadata.noMetadata')}</span>
                </div>
            {/if}
        </div>
    </div>
</div>

<style>
    .tag-form { display: grid; gap: 0.75rem; }
    .tag-form label { display: grid; gap: 0.3rem; color: var(--text-secondary); font-size: 0.85rem; }
    .tag-form input, .tag-form textarea { background: var(--bg-surface); color: var(--text-primary); border: 1px solid var(--border-color); border-radius: var(--radius-md); padding: 0.65rem; }
    .tag-form .cover-remove { display: flex; align-items: center; }
    .cover-preview { width: 100px; height: 100px; object-fit: cover; }
    .edit-button, .tag-actions button { background: var(--bg-surface); color: var(--text-primary); border: 1px solid var(--border-color); border-radius: var(--radius-md); padding: 0.6rem 1rem; cursor: pointer; }
    .edit-button { align-self: flex-start; }
    .tag-actions { display: flex; justify-content: flex-end; gap: 0.5rem; }
    .modal-backdrop {
        position: fixed;
        inset: 0;
        background: var(--backdrop-modal);
        backdrop-filter: blur(6px);
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: var(--z-modal, 4000);
        padding: calc(16px + var(--safe-area-top, 0px)) 16px calc(16px + var(--safe-area-bottom, 0px));
    }

    .modal {
        background: var(--bg-elevated);
        border: 1px solid var(--border-color);
        border-radius: var(--radius-lg);
        width: min(680px, 100%);
        max-height: 90dvh;
        display: flex;
        flex-direction: column;
        overflow: hidden;
        box-shadow: var(--shadow-lg);
    }

    .modal-header {
        display: flex;
        align-items: center;
        gap: 0.9rem;
        padding: 1.15rem 1.25rem 1rem;
        border-bottom: 1px solid var(--border-color);
        flex-shrink: 0;
        position: relative;
    }

    .cover-thumb {
        width: 54px;
        height: 54px;
        border-radius: var(--radius-md);
        background: var(--bg-surface);
        border: 1px solid var(--border-color);
        overflow: hidden;
        display: flex;
        align-items: center;
        justify-content: center;
        color: var(--text-subdued);
        flex-shrink: 0;
    }

    .cover-thumb img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        display: block;
    }

    .modal-title {
        flex: 1;
        min-width: 0;
    }

    .modal-title h2 {
        margin: 0;
        font-size: 1.05rem;
        font-weight: var(--font-weight-bold);
        color: var(--text-primary);
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
    }

    .subtitle {
        margin: 0.15rem 0 0;
        font-size: 0.82rem;
        color: var(--text-secondary);
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
    }

    .spec-pills {
        display: flex;
        flex-wrap: wrap;
        gap: 0.35rem;
        margin-top: 0.45rem;
    }

    .spec-pill {
        font-size: 0.7rem;
        font-weight: var(--font-weight-semibold);
        color: var(--text-secondary);
        background: var(--bg-surface);
        border: 1px solid var(--border-color);
        border-radius: var(--radius-sm);
        padding: 0.12rem 0.45rem;
        line-height: 1.3;
    }

    .close-btn {
        background: var(--bg-surface);
        border: 1px solid var(--border-color);
        color: var(--text-secondary);
        cursor: pointer;
        border-radius: 50%;
        width: 32px;
        height: 32px;
        min-width: 32px;
        min-height: 32px;
        display: flex;
        align-items: center;
        justify-content: center;
        align-self: flex-start;
        flex-shrink: 0;
        transition:
            background var(--transition-fast),
            color var(--transition-fast);
    }

    .close-btn:hover {
        background: var(--bg-highlight);
        color: var(--text-primary);
    }

    .modal-body {
        padding: 1rem 1.25rem 1.25rem;
        overflow-y: auto;
        overscroll-behavior: contain;
        display: flex;
        flex-direction: column;
        gap: 1.25rem;
    }

    .section-label {
        font-size: 0.68rem;
        font-weight: var(--font-weight-semibold);
        text-transform: uppercase;
        letter-spacing: 0.1em;
        color: var(--text-subdued);
        margin: 0 0 0.5rem;
    }

    .metadata-grid {
        display: flex;
        flex-direction: column;
        gap: 0;
        border: 1px solid var(--border-color);
        border-radius: var(--radius-md);
        overflow: hidden;
    }

    .metadata-row {
        display: grid;
        grid-template-columns: minmax(115px, 32%) 1fr;
        align-items: baseline;
        gap: 0.75rem;
        padding: 0.52rem 0.85rem;
        border-bottom: 1px solid var(--border-color);
        transition: background var(--transition-fast);
    }

    .metadata-row:last-child {
        border-bottom: none;
    }

    .metadata-row:hover {
        background: var(--bg-surface);
    }

    .meta-key {
        font-size: 0.78rem;
        color: var(--text-secondary);
    }

    .meta-value {
        font-size: 0.83rem;
        color: var(--text-primary);
        word-break: break-word;
        min-width: 0;
        user-select: text;
    }

    .file-path-row {
        align-items: center;
    }

    .path-value-wrap {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        min-width: 0;
    }

    .path {
        flex: 1;
        font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
        font-size: 0.73rem;
        color: var(--text-secondary);
        word-break: break-all;
    }

    .copy-path-btn {
        background: transparent;
        border: 1px solid var(--border-color);
        color: var(--text-secondary);
        border-radius: var(--radius-sm);
        width: 26px;
        height: 26px;
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        flex-shrink: 0;
        transition:
            background var(--transition-fast),
            color var(--transition-fast);
    }

    .copy-path-btn:hover {
        background: var(--bg-highlight);
        color: var(--text-primary);
    }

    .lyrics-block {
        background: var(--bg-surface);
        border: 1px solid var(--border-color);
        border-radius: var(--radius-md);
        padding: 1rem;
        font-size: 0.82rem;
        color: var(--text-secondary);
        line-height: 1.7;
        white-space: pre-wrap;
        user-select: text;
        margin: 0;
        max-height: 200px;
        overflow-y: auto;
    }

    .no-metadata {
        padding: 1.5rem;
        text-align: center;
        color: var(--text-subdued);
        font-size: 0.85rem;
        background: var(--bg-surface);
        border-radius: var(--radius-md);
    }

    /* Mobile: uses shared .mobile-menu-backdrop / .mobile-menu-sheet from app.css */
    :global(html.layout-mobile) .modal-header {
        padding: 0.25rem 1rem 0.75rem;
    }

    :global(html.layout-mobile) .modal-body {
        padding: 0.75rem 1rem 1rem;
    }

    :global(html.layout-mobile) .close-btn {
        width: 44px;
        height: 44px;
        min-width: 44px;
        min-height: 44px;
    }

    :global(html.layout-mobile) .lyrics-block {
        max-height: none;
        overflow-y: visible;
    }

    :global(html.layout-mobile) .meta-key {
        min-width: 0;
        font-size: var(--font-size-xs);
    }

    :global(html.layout-mobile) .copy-path-btn {
        width: 44px;
        height: 44px;
        min-width: 44px;
        min-height: 44px;
    }

    :global(html.layout-mobile) .meta-value {
        font-size: 0.8rem;
    }

    :global(html.layout-mobile) .metadata-row {
        grid-template-columns: minmax(90px, 35%) 1fr;
        padding: 0.55rem 0.75rem;
        gap: 0.5rem;
    }
</style>
