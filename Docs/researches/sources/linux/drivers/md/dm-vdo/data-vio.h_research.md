# Research: sources/linux/drivers/md/dm-vdo/data-vio.h

## Purpose

This header defines the `data_vio` request object and the helper API for launching VDO data I/O work on the correct subsystem threads. It is the shared contract between user-bio handling, block-map traversal, physical allocation, dedupe/hash, compression/packer, journal, and cleanup code.

## Important APIs/Data Structures

- `enum async_operation_number` identifies the last major asynchronous operation for diagnostics.
- `struct lbn_lock` records the logical block, lock state, waiters, and owning logical zone.
- `struct tree_lock` stores block-map traversal state, page-load/allocation lock state, and `tree_slots` for every block-map height.
- `struct zoned_pbn`, `struct allocation`, and `struct reference_updater` describe physical mappings, pending allocations, and journal/reference-count operations.
- `struct compression_state` plus `struct data_vio_compression_status` track compression, packer placement, compressed block storage, and cancellation state.
- `struct data_vio` is the main request carrier, embedding waiter/completion state, mapping/allocation/hash/compression fields, user bio information, and reusable buffers.
- Inline launch/assert helpers target logical, allocated, duplicate, mapped, new-mapped, journal, packer, CPU, and bio-ack threads.

## Control Flow

- Pool code obtains a `data_vio`, initializes its request-specific fields, and queues it to the logical-zone callback path.
- Logical-zone helpers set callbacks for LBN lock acquisition, block-map lookup, and mapping updates.
- Physical-zone helpers route allocation, reference-count, duplicate-block, mapped-block, and new-mapped-block work to the correct zone thread.
- Journal and CPU helpers move the same completion to recovery-journal and CPU work queues for remapping records, hashing, compression, read completion, and bio acknowledgement.
- Cleanup helpers continue the completion through lock release and resource recycling after request completion or error.

## Dependencies

- Kernel headers: atomics, bios, and linked lists.
- VDO headers: `block-map.h`, `completion.h`, `constants.h`, `dedupe.h`, `encodings.h`, `logical-zone.h`, `physical-zone.h`, `vdo.h`, `vio.h`, `wait-queue.h`, and `indexer.h`.
- Uses assertion helpers from `permassert.h` and shared typed identifiers from `types.h`.
- Depends on compression and packer structures by pointer, allowing the implementation to fill in behavior in `data-vio.c` and packer modules.

## Integration Points

- `block-map.c` reads and updates the embedded `tree_lock` and `page_completion` while locating and modifying block-map entries.
- Logical zones use `lbn_lock` and wait queues to serialize concurrent operations on an LBN.
- Physical zones use `allocation`, `zoned_pbn`, and `reference_updater` for allocation, PBN locks, and reference-count changes.
- Dedupe/hash code consumes `record_name`, `hash_zone`, `hash_lock`, and duplicate mapping fields.
- Packer/compression code consumes `compression` fields and stage helpers such as `advance_data_vio_compression_stage()` and `cancel_data_vio_compression()`.
- Admin and target code use the pool API to create, drain, resume, inspect, and destroy request resources.

## Risks

- The struct is intentionally broad and reused from a pool. Fields before the embedded `vio` are reset for each request, while later allocated buffers persist; mistakes in reset boundaries can leak state between bios.
- Thread assert helpers are diagnostic only. Callers still need to choose the right launch helper before mutating zone-owned state.
- Bitfield flags (`read`, `write`, `fua`, `is_zero`, `is_discard`, `is_partial`, and others) drive major control-flow choices; inconsistent combinations can route a request down the wrong path.
- Compression status is atomic because packer cancellation can race with other paths. Direct access to `compression.status` would bypass required barriers.
- `data_vio_has_allocation()` treats `VDO_ZERO_BLOCK` as no allocation, so zero block reservation must remain globally true.

## Test/Build Signals

- Build signal: this header is included by several VDO subsystems; type or helper changes should be validated by compiling block-map, dedupe, packer, physical-zone, logical-zone, and target users.
- Runtime signal: thread assertions in inline helpers should stay quiet under normal read/write/discard workloads.
- Behavioral signal: request reuse should not retain prior LBNs, mappings, hash locks, allocation locks, compression state, or bio pointers.
- Failure signal: diagnostic operation names, pool dumps, and data-vio error stats are the main observability hooks when a request stalls or fails.
