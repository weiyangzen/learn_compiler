# Research: sources/linux/drivers/md/dm-integrity.c

## Purpose

This file implements the Device Mapper `integrity` target. It adds persistent per-sector or per-block integrity tags to a block device, optionally computes tags with an internal hash, supports journaled/direct/bitmap/recovery/inline modes, replays or initializes on-disk metadata, and exposes target status and queue limits to the DM core.

## Important APIs/Data Structures

- `struct dm_integrity_c` is the target context. It owns data and metadata devices, tag geometry, journal layout, workqueues, crypto transforms, `dm_io_client`, `dm_bufio_client`, bitmaps, replay state, in-progress ranges, and superblock state.
- `struct superblock`, `struct journal_entry`, and `struct journal_sector` define the on-disk metadata format, including magic/version fields, journal section counts, tag size, recalculation state, bitmap flags, commit IDs, journal MAC bytes, and inline mode flags.
- `struct dm_integrity_io` is per-bio private data used by `.map` and `.end_io`; it tracks the operation, logical range, metadata position, bio details for restoration, integrity payloads, in-flight completion counts, and async hash requests.
- `dm_integrity_ctr()`, `dm_integrity_dtr()`, `dm_integrity_map()`, `dm_integrity_end_io()`, `dm_integrity_postsuspend()`, `dm_integrity_resume()`, `dm_integrity_status()`, `dm_integrity_iterate_devices()`, and `dm_integrity_io_hints()` are wired into `integrity_target`.
- Crypto-related state includes `struct alg_spec`, `internal_shash`, `internal_ahash`, `journal_crypt`, `journal_mac`, `ahash_req_pool`, journal scatterlists, and per-section skcipher requests.
- Range serialization uses `struct dm_integrity_range`, the `in_progress` rbtree, `wait_list`, and `endio_wait` waitqueue to avoid racing metadata updates for overlapping logical sectors.

## Control Flow

- Module initialization creates `journal_io_cache` and registers the `"integrity"` target. Module exit unregisters it and destroys the cache.
- Constructor flow parses the table arguments, opens the data and optional metadata devices, validates tag/block/mode settings, initializes crypto and mempools, reads or formats the superblock, computes journal and metadata geometry, creates `dm-bufio`, allocates journal/bitmap structures, configures max I/O length, and marks target capabilities such as flush/discard/integrity needs.
- Normal bio mapping starts in `dm_integrity_map()`. It records the operation, validates boundaries and block alignment, checks external integrity payload size unless using internal hashes, maps logical sectors to data and metadata locations, handles flush/discard special cases, and submits or offloads work.
- Non-inline modes continue through `dm_integrity_map_continue()`. Journal mode writes may reserve journal entries, copy data and tags into the in-memory journal, and trigger commit/writeback; reads may be satisfied from newer journal entries before reaching the data device. Direct and bitmap modes submit data bios while metadata verification or tag writes are handled by `integrity_metadata()`.
- Inline mode uses `dm_integrity_map_inline()` to attach generated integrity payloads to the same data bio and to recheck reads in `.end_io`.
- Journal commit and writeback are split between `integrity_commit()` and `integrity_writer()`. Commit pads partial sections, stamps commit IDs, writes encrypted/MACed journal sections, releases flush bios, and queues writer work when the journal crosses its watermark. Writer work copies committed journal data and tags back to their final locations.
- Resume and suspend are recovery boundaries. `dm_integrity_resume()` rereads the superblock, handles dirty bitmaps, replays journal sections, starts recalculation when needed, and registers a reboot notifier. `dm_integrity_postsuspend()` drains recalculation and commit/write queues, flushes metadata, clears or initializes journal/bitmap state, and unregisters the notifier.
- Recalculation (`integrity_recalc()` and `integrity_recalc_inline()`) walks from `sb->recalc_sector`, reads existing data, recomputes tags with the internal hash, writes metadata or inline integrity payloads, and periodically persists progress in the superblock.

## Dependencies

- Device Mapper core APIs provide target registration, table parsing, device references, target offsets, queue-limit stacking, bio splitting, per-bio data, audit logging, and suspend/resume hooks.
- `dm_io` is used for synchronous and asynchronous metadata, journal, superblock, and recalculation reads/writes.
- `dm-bufio` caches metadata blocks and flushes dirty buffers.
- Linux block integrity APIs validate or attach external `bio_integrity_payload` data in non-internal-hash and inline modes.
- Crypto APIs (`shash`, `ahash`, `skcipher`, `crypto_memneq`) implement internal tags, HMAC-like journal protection, and optional journal encryption.
- Kernel workqueues, timers, completions, mempools, rbtree helpers, page lists, reboot notifiers, and block-layer bio helpers provide concurrency and memory-allocation guarantees.

## Integration Points

- Userspace integrates through the DM table line for target type `integrity`, with direct arguments `device`, `start`, `tag_size`, and mode plus optional settings such as `meta_device`, `internal_hash`, `journal_crypt`, `journal_mac`, `recalculate`, `allow_discards`, `sectors_per_bit`, and `bitmap_flush_interval`.
- The target exposes status through `dm_integrity_status()`: info mode reports mismatch count, provided sectors, and recalculation sector; table mode reconstructs the table arguments; IMA mode emits measurement data.
- Queue limits are adjusted in `dm_integrity_io_hints()` so upper layers see correct logical block size, DMA alignment, discard granularity, integrity metadata size, and integrity interval.
- `dm_integrity_iterate_devices()` tells the DM core which underlying device ranges back the target, differing between internal metadata layouts and an external metadata device.
- The target participates in global lifecycle events through `postsuspend`, `resume`, and a reboot notifier that forces bitmap mode toward synchronous flushing.

## Risks

- On-disk compatibility is sensitive. Superblock version, tag size, block size, inline flag, journal MAC flag, interleave geometry, padding behavior, and bitmap bit size must match the loaded target configuration.
- Metadata and data ordering are critical. Journal entries move through in-progress, uncommitted, committed, and free states; missing barriers or premature reuse can expose stale data or tags.
- Internal-hash verification has security consequences. Recalculation with keyed HMAC is intentionally restricted unless `legacy_recalculate` is requested.
- Range locking is central to correctness. Bugs in `add_new_range()`, journal lookups, or bitmap queueing can allow overlapping I/O to observe inconsistent data/tag pairs.
- Memory pressure paths use mempools and fallbacks, but large journals, scatterlists, recalculation buffers, and bio integrity payloads can still fail construction or force smaller chunks.
- Discard handling is mode-dependent and only allowed with internal hashes; incorrect discard tag filling can create false verification success or persistent mismatch.

## Test/Build Signals

- Build signal: `dm_integrity_init()` must compile and register `integrity_target` with version `{1, 14, 0}` and feature flags `DM_TARGET_SINGLETON | DM_TARGET_INTEGRITY`.
- Constructor tests should cover all modes (`J`, `D`, `B`, `R`, `I`), external metadata, block sizes, tag sizes, journal sizes, hash/MAC/cipher arguments, discard enablement, and invalid superblock mismatch cases.
- Runtime signals include target status mismatch count, recalculation progress, journal replay messages, audit logs for constructor/destructor and journal replay mismatches, and block-layer I/O errors surfaced through `dm_integrity_io_error()`.
- Suspend/resume tests should verify dirty bitmap replay, journal replay, flush/FUA ordering, reboot-notifier synchronous behavior, and clean teardown with empty `in_progress` and `wait_list`.
- Inline mode needs separate coverage because it depends on block integrity profiles and attaches integrity payloads to data bios rather than storing tags in separate metadata blocks.
