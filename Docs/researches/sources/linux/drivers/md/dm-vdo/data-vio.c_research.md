# Research: sources/linux/drivers/md/dm-vdo/data-vio.c

## Purpose

This file implements `data_vio`, the state machine that services user bios for a VDO device. It handles request pooling and throttling, logical-block locking, reads, writes, discards, partial-block read-modify-write, compression, dedupe preparation, physical allocation, journaled metadata updates, reference-count updates, cleanup, and error handling.

## Important APIs/Data Structures

- Public APIs include `make_data_vio_pool`, `free_data_vio_pool`, `vdo_launch_bio`, `drain_data_vio_pool`, `resume_data_vio_pool`, `complete_data_vio`, `handle_data_vio_error`, `data_vio_allocate_data_block`, `release_data_vio_allocation_lock`, `uncompress_data_vio`, `update_metadata_for_data_vio_write`, `launch_compress_data_vio`, `write_data_vio`, and `continue_data_vio_with_block_map_slot`.
- `struct data_vio_pool` owns preallocated `data_vio` objects, a funnel queue for completed requests, admin state, a spinlock, and two `struct limiter` instances.
- `struct limiter` tracks bounded resources for all data_vios and for discard permits, with waiter bio lists and blocked submitter wait queues.
- `struct data_vio` contains the request state: logical lock, tree lock, mapped/new/duplicate PBNs, allocation state, dedupe/hash state, compression state, journal updaters, user bio, flags, and embedded `struct vio`.
- `ASYNC_OPERATION_NAMES` and `last_async_operation` provide diagnostic context for failures.

## Control Flow

- `vdo_launch_bio()` records arrival time, acquires a discard permit if needed, acquires a free data_vio, and calls `launch_bio()`; if resources are exhausted, it queues the bio and blocks the submitter.
- `launch_bio()` normalizes the bio into `data_vio` flags and buffers, computes the LBN, then `launch_data_vio()` queues `attempt_logical_block_lock()` on the owning logical zone.
- `attempt_logical_block_lock()` serializes operations on the same LBN. Pure reads may be satisfied from an in-flight writer's buffer when safe; otherwise waiters are chained behind the lock holder.
- After `vdo_find_block_map_slot()` returns, `continue_data_vio_with_block_map_slot()` chooses the read path, allocation/dedupe/write path, zero/discard metadata-only path, or immediate discard completion for unallocated block-map pages.
- Reads fetch the current mapping with `vdo_get_mapped_block()`, issue data I/O or synthesize zero reads, decompress compressed fragments if needed, copy partial data back to the user bio, acknowledge, and clean up.
- Writes allocate physical blocks when needed, optionally acknowledge early, hash for dedupe, attempt compression/packing, write data, journal remapping, update reference counts, then call `vdo_put_mapped_block()`.
- Cleanup releases hash locks, allocation/PBN locks, recovery locks, logical locks, and flush-generation locks in staged callbacks before returning the data_vio to the pool or advancing a multi-block discard.

## Dependencies

- Kernel APIs: atomic operations, bios, block-device flags, device-mapper, jiffies, LZ4, spinlocks, wait queues, scheduler I/O sleep, and memory/string helpers.
- VDO modules: block map, dedupe/hash zones, dump, encodings, int-map, I/O submitter, logical/physical zones, packer, recovery journal, slab depot, VIO, wait queue, logging, memory allocation, and status codes.
- Compression uses `LZ4_compress_default()` and `LZ4_decompress_safe()` with packer data structures from `packer.h`.
- Dedupe naming uses `murmurhash3_128()` and hash-zone selection.

## Integration Points

- Device-mapper submission enters here through `vdo_launch_bio()` using the pool attached to `struct vdo`.
- Block-map integration provides slot discovery, current mapping reads, and final mapping writes.
- Physical-zone and slab-depot integration handles allocation, PBN locks, reference counts, and lock downgrade/release.
- Recovery journal integration records data remapping and block-map allocation operations before reference counts and block-map entries are committed.
- Hash-zone and packer modules consume data_vio state for dedupe and compression decisions.
- Admin code drains/resumes the data_vio pool during suspend or shutdown.

## Risks

- The state machine crosses many threads. Each callback must set the correct target thread before touching logical-zone, physical-zone, hash-zone, packer, journal, or CPU-only state.
- Early write acknowledgement improves latency but makes later metadata/data errors fatal; those paths must enter read-only mode reliably.
- Logical lock transfer is complex, especially when waiters interact with compression packer blocking.
- Pool waiters block submitter threads on kernel wait queues. Accounting errors in limiters can strand bios or overcommit preallocated VIOs.
- Partial discards and partial writes require read-modify-write; mistakes can expose stale bytes or incorrectly acknowledge multi-block discards.
- Compression cancellation uses atomic packed state and memory barriers. Incorrect transitions could leave a VIO stuck in the packer or written twice.

## Test/Build Signals

- Build signal: this file exercises most dm-vdo cross-module contracts and should catch signature drift in block-map, logical/physical zone, packer, recovery journal, and VIO APIs.
- Runtime signal: pool counters (`busy`, `max_busy`, waiters), bio acknowledged/completed stats, and `dump_data_vio_pool()` should reflect resource use under reads, writes, discards, and pressure.
- Behavioral signal: full reads, zero reads, partial writes, partial discards, FUA writes, no-space dedupe fallback, compression-disabled writes, and multi-block discards cover major branches.
- Failure signal: errors should update diagnostic stats with `get_data_vio_operation_name()` and either complete the user bio with status or enter read-only mode when post-acknowledgement consistency is at risk.
