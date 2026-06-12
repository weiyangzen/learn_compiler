# Research: sources/linux/drivers/md/dm-vdo/repair.c

## Purpose

`repair.c` implements dm-vdo dirty-load recovery and read-only rebuild support. It reads the entire recovery journal from disk, finds valid journal boundaries, extracts journal entries, replays block-map mappings, replays recovery entries into slab journals, optionally rebuilds reference counts from the block map, flushes recovered metadata, and reinitializes the recovery journal with the repaired tail and usage counters.

The file uses a single `struct repair_completion` to coordinate asynchronous journal reads, block-map page recovery, slab depot loading, slab journal replay, reference-count rebuild, metadata drains, and final parent completion notification.

## Important APIs/Data Structures

The exported APIs are:

- `vdo_repair(struct vdo_completion *parent)`: entry point called on the admin thread to recover or rebuild a dirty VDO. It allocates repair state, reads the journal with metadata VIOs, and launches parse/replay work when reads complete.
- `vdo_replay_into_slab_journals(struct block_allocator *allocator, void *context)`: callback used by slab depot loading to replay the recovery journal entries that affect slabs owned by a specific physical-zone allocator.

`struct numbered_block_mapping` stores a block-map slot, the new packed block-map entry, and a serial number preserving original journal order. It is sorted by block-map page/slot and then by journal order so all updates for one page can be applied efficiently without losing ordering for repeated updates to the same slot.

`struct recovery_point` identifies a precise journal-entry position by block sequence number, sector number, entry number, and whether the increment half of the current entry has been applied to slab journals.

`struct repair_completion` extends `struct vdo_completion` with repair state. Key fields include the full `journal_data` buffer, journal-read VIOs and counters, parsed head/tail values, `highest_tail`, usage counters, the `entries` array and heap state for block-map replay, page-completion concurrency state, recovery points for slab-journal replay, and read-only-rebuild progress fields for walking block-map leaves.

The file also defines a min-heap over `numbered_block_mapping` entries. The callbacks order by block-map page PBN, slot, and serial number.

## Control Flow

`vdo_repair()` runs on the admin thread. It logs the recovery/rebuild reason based on `vdo->load_state`, allocates a `repair_completion` sized with a bounded number of page completions, allocates a full recovery-journal data buffer, allocates enough metadata VIOs to read the journal in `MAX_BLOCKS_PER_VIO` chunks, and submits all reads. Each read completes through `read_journal_endio()` into `finish_journal_load()`. When all reads complete, VIO components are freed, the repair completion is prepared for logical-zone block-map recovery, and `parse_journal()` is run.

Journal parsing starts with `find_recovery_journal_head_and_tail()`, which scans all ring positions, validates nonce/recovery-count/format/entry-count, ignores blocks in the wrong ring position, records the highest sequence number at or beyond the superblock tail, and derives block-map and slab-journal heads from valid headers. If no entries are found, parsing succeeds with no replay work.

For normal recovery, `parse_journal_for_recovery()` walks from the minimum head through `highest_tail`. It stops at the first invalid header, format mismatch, torn sector, short sector, or not-full block. It computes the last usable `tail_recovery_point`, counts entries, validates head ordering, rejects unsupported old-format recovery, extracts new mappings with `extract_new_mappings()`, and recomputes logical-block and block-map-data-block usage counters with `compute_usages()`.

For read-only rebuild, `parse_journal_for_rebuild()` tolerates old-format blocks when valid, allocates an upper-bound entry array from `block_map_head` through `highest_tail`, and calls `extract_entries_from_block()` to append valid entries from each exact block. This path is more tolerant because read-only rebuild may need to ignore damaged entries while reconstructing from the block map.

Block-map recovery is handled by `recover_block_map()` on logical zone 0. If there are no entries, it frees `journal_data` and loads the slab depot. Otherwise it heapifies the parsed mappings, incrementally pops sorted entries, fetches each needed block-map page, applies all mappings for that page in original journal order using `apply_journal_entries_to_page()`, marks pages dirty, and releases page completions. `finish_if_done()` advances to `flush_block_map()` when all entries are applied and no page requests remain.

Slab depot loading then branches by mode. For normal recovery, `load_slab_depot()` prepares `drain_slab_depot()` and calls `vdo_load_slab_depot()` with `VDO_ADMIN_STATE_LOADING_FOR_RECOVERY`; allocator callbacks enter `vdo_replay_into_slab_journals()`, which sets recovery points and calls `add_slab_journal_entries()`. That loop validates entries, alternates increment and decrement halves, filters entries to slabs owned by the current allocator, and calls `vdo_attempt_replay_into_slab()` until all relevant slab journal entries are replayed or space is temporarily unavailable.

For read-only rebuild, slab depot loading prepares `rebuild_reference_counts()`. That allocates reference counters, invalidates the block-map page cache to avoid deep completion recursion, traverses block-map tree pages to count block-map data blocks, then `rebuild_from_leaves()` fetches leaf pages and `rebuild_reference_counts_from_page()` reconstructs data-block reference counts while unmapping invalid/out-of-range entries.

Finalization drains dirty metadata. `flush_block_map_updates()` drains the block map after reference-count rebuild; `drain_slab_depot()` drains slab metadata and then `finish_repair()` updates completed recovery counts, calls `vdo_initialize_recovery_journal_post_repair()` with `highest_tail` and recomputed usage counters, frees repair state, and either launches the parent completion for read-only rebuild or continues by allocating reference counters for normal operation.

## Dependencies

This file depends on Linux min-heap support and dm-vdo subsystems:

- `recovery-journal.h` for journal structure, sequence/ring helpers, and post-repair initialization.
- `encodings.h` and `constants.h` for packed journal block headers, sector validation, packed entry formats, old/new metadata types, and entry capacities.
- `block-map.h` for page cache access, page writes, tree traversal, block-map slots, and packed block-map entries.
- `slab-depot.h` for slab lookup, allocator callbacks, slab journal replay, depot loading/draining, and reference-count adjustment.
- `io-submitter.h`, `completion.h`, `wait-queue.h`, and VIO helpers for asynchronous metadata reads and callback scheduling.
- `vdo.h`, `types.h`, `logger.h`, `memory-alloc.h`, and `permassert.h` for load-state decisions, allocation, logging, assertions, and core VDO types.

## Integration Points

`dm-vdo-target.c` invokes `vdo_repair()` during dirty load or rebuild paths. `slab-depot.c` calls `vdo_replay_into_slab_journals()` while loading/recovering per-zone block allocators. `recovery-journal.c` writes the exact on-disk structures parsed here and accepts the repaired tail/usage state through `vdo_initialize_recovery_journal_post_repair()`. `block-map.c` supplies the page-cache and tree traversal operations used for journal replay and reference-count rebuild.

The file also bridges recovery semantics between logical and physical zones: block-map replay happens on logical zone 0, slab-journal replay happens on physical-zone allocator threads, and final drains occur on the admin thread.

## Risks

Journal boundary detection is integrity-critical. Incorrectly accepting stale, wrong-position, torn, mixed-format, or old-recovery-count blocks could replay invalid data; incorrectly rejecting valid blocks can lose acknowledged writes. The code mitigates this with nonce/recovery-count checks, check-byte sector validation, sequence/ring-position checks, and head/tail validation.

The normal recovery path rejects old-format journals as unsupported, while read-only rebuild can parse old-format entries. Format-mixing handling deliberately enters read-only mode. Any future format change needs explicit compatibility logic in both parsing paths.

The block-map replay heap is subtle. It sorts by page/slot/order but applies ranges by walking entries backward. Ordering for repeated updates to the same slot depends on the combination of heap ordering, returned element positions, and reverse application. Changes here require targeted tests with multiple journal entries for the same LBN and same block-map page.

Asynchronous page recovery tracks `launching`, `outstanding`, `current_entry`, `current_unfetched_entry`, and circular page completions. Bugs can produce lost completions, premature finalization, or stack-depth problems, especially on cache hits or load errors.

Recovery and rebuild deliberately mutate metadata after detecting corruption or invalid mappings. Error paths must consistently enter read-only mode when continued operation would be unsafe, free large buffers once no longer needed, and preserve parent completion results.

## Test/Build Signals

Build signals include successful compilation against Linux `min_heap` APIs, VDO completion types, packed encoding functions, and block-map/slab-depot interfaces. Runtime assertions check completion type, admin/logical/physical thread affinity, heap ordering expectations, and entry-count upper bounds.

Recovery tests should include clean dirty-load replay, torn final sector, torn final block, invalid headers, stale recovery counts, wrong ring positions, mixed old/new formats, unsupported old-format normal recovery, valid read-only rebuild with old-format entries, repeated updates to the same block-map slot, invalid/out-of-range block-map entries, zero-entry journals, and journal head/tail boundary edge cases.

Integration tests should verify that slab journal replay is per-allocator and handles tail-block space waits, that block-map pages are flushed before slab depot drain, that reference counts are rebuilt correctly in forced rebuild/upgrade modes, and that `vdo_initialize_recovery_journal_post_repair()` receives the correct tail and usage counts.
