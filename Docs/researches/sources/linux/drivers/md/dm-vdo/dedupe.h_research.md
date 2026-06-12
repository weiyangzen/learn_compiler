# Research: sources/linux/drivers/md/dm-vdo/dedupe.h

## Purpose

`dedupe.h` declares the public interface and shared data structures for dm-vdo deduplication. It exposes hash-zone construction, teardown, drain/resume, statistics, diagnostics, index control, timeout tuning, and the entry points used by data VIO write processing.

## Important APIs and Data Structures

- `struct dedupe_context` combines a `struct uds_request`, list/funnel-queue links, submission timestamp, requestor `data_vio`, owning `hash_zone`, and atomic state. It exists so UDS requests can time out without reusing storage still owned by an in-flight UDS callback.
- `struct hash_zone` represents one hash-thread shard. It stores zone number, admin state, owning thread ID, hash-lock int map, free lock pool, statistics, lock array, dedupe-context lists, timeout completion/timer, active context count, and an array of contexts sized by `MAXIMUM_VDO_USER_VIOS`.
- `struct hash_lock` and `struct hash_zones` are opaque to users of the header.
- Write-path APIs are `vdo_get_duplicate_lock()`, `vdo_acquire_hash_lock()`, `vdo_continue_hash_lock()`, `vdo_release_hash_lock()`, `vdo_clean_failed_hash_lock()`, and `vdo_share_compressed_write_lock()`.
- Lifecycle APIs are `vdo_make_hash_zones()`, `vdo_free_hash_zones()`, `vdo_drain_hash_zones()`, `vdo_resume_hash_zones()`, `vdo_finish_dedupe_index()`, and `vdo_set_dedupe_state_normal()`.
- Control and introspection APIs include `vdo_select_hash_zone()`, `vdo_dump_hash_zones()`, `vdo_get_dedupe_index_state_name()`, `vdo_get_dedupe_index_timeout_count()`, `vdo_message_dedupe_index()`, `vdo_start_dedupe_index()`, and `vdo_get_dedupe_statistics()`.
- Timeout globals are `vdo_dedupe_index_timeout_interval` and `vdo_dedupe_index_min_timer_interval`, with setter functions that clamp and derive jiffies in `dedupe.c`.

## Control Flow

Callers create hash zones with `vdo_make_hash_zones()` after thread and geometry configuration is available. During normal I/O, a data VIO selects a `hash_zone`, calls `vdo_acquire_hash_lock()` on that zone thread, and later re-enters via `vdo_continue_hash_lock()` after write/compress/dedupe work. Cleanup paths call `vdo_release_hash_lock()` or `vdo_clean_failed_hash_lock()`.

Lifecycle flow is suspend/drain with `vdo_drain_hash_zones()`, resume with `vdo_resume_hash_zones()`, and final teardown through `vdo_free_hash_zones()`. Index state is adjusted through `vdo_start_dedupe_index()` during load or `vdo_message_dedupe_index()` from dmsetup messages.

## Dependencies

The header includes Linux list and timer support plus VDO/UDS headers for index requests, admin state, constants, statistics, types, and wait queues. It forward-references `data_vio`, `pbn_lock`, `vdo`, `vdo_completion`, and other VDO-defined types through included headers.

## Integration Points

- `dm-vdo-target.c` uses lifecycle, index, and statistics APIs while loading, suspending, resuming, and reporting target status.
- Data VIO and compression code use the write-path APIs to coordinate dedupe, compressed writes, duplicate PBN locks, and cleanup.
- `dump.c` calls `vdo_dump_hash_zones()` for diagnostic dumps.
- Stats/status paths use `vdo_get_dedupe_statistics()` and `vdo_get_dedupe_index_state_name()`.

## Risks

- `struct hash_zone` exposes internal lists and timers even though the operations are implemented in `dedupe.c`; external code must not mutate those fields directly.
- The fixed context array size ties UDS concurrency to `MAXIMUM_VDO_USER_VIOS`. Changing that constant affects memory footprint and timeout behavior.
- Thread affinity is implicit in the API: many functions must run on the owning hash-zone or physical-zone thread even though the header cannot enforce it.
- Timeout interval globals are writable module-level state; callers should use setters so jiffies mirrors remain valid.
- `vdo_get_dedupe_index_timeout_count()` is declared here but not present in the inspected `dedupe.c`, which is a build/link signal to verify against the surrounding tree.

## Test/Build Signals

- Header consumers should compile with opaque `hash_lock`/`hash_zones` usage and no direct dependency on private state-machine enums.
- Build should verify that every declared symbol has an implementation in the linked subset or another allowed compilation unit.
- Lifecycle tests should cover create/free with zero and nonzero hash-zone counts, drain/resume sequencing, and index message handling.
- API usage tests should confirm data VIO callers enter on the correct thread and release hash locks on both success and error paths.
