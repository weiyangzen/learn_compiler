# Research: sources/linux/drivers/md/dm-vdo/indexer/index.h

## Purpose

This header defines the internal high-level `uds_index` representation and the zone/request-stage interface used by session and worker queues. It describes the index as a set of mostly independent zones backed by shared volume, volume-index, layout, and chapter-writer components.

## Important APIs/Data Structures

`index_callback_fn` is the completion callback from index workers to session code. `struct index_zone` holds a zone's open and writing chapters plus virtual chapter bounds. `struct uds_index` holds persistence flags, load context, layout, volume index, volume, zones, virtual chapter range, save markers, chapter writer, callback, triage queue, and flexible zone queue array. `enum request_stage` defines triage, index, and message dispatch stages.

## Control Flow

`uds_make_index` constructs the structure and queues, while `uds_free_index` finishes queues and releases components. Requests are enqueued by stage; triage may reroute sparse cache work before a zone queue handles the operation. Save and idle APIs are called after session-level draining.

## Dependencies

It includes `index-layout.h`, `index-session.h`, `open-chapter.h`, `volume.h`, and `volume-index.h`, tying together most major indexer subsystems.

## Integration Points

`index-session.c` calls lifecycle, save, replacement, stats, queue, and idle functions. `open-chapter.c` and `sparse-cache.c` need `struct uds_index` and `struct index_zone` for save/load and per-zone sparse operations. `volume-index.c` and layout code integrate through fields referenced by implementation code.

## Risks

The header creates circular conceptual dependencies between index, session, and open chapter; changes to structure layout can ripple widely. The flexible `zone_queues[]` allocation must match `zone_count`. Callers must respect that `uds_save_index` assumes requests have been drained or the function itself has waited for the chapter writer.

## Test/Build Signals

Build coverage should catch all structural field users across the listed files. Runtime signals include correct queue selection, zone count handling, save/idle behavior, and memory usage calculation.
