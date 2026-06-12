# Research: sources/linux/drivers/md/dm-vdo/vio.c

## Purpose
`vio.c` implements VDO I/O object helpers. It allocates and frees VIO-backed bios, resets bios for metadata I/O, translates bio sectors to physical block numbers, tracks bio statistics, records VIO errors, and provides a thread-affine pool of preallocated metadata VIOs.

## Important APIs/Data Structures
- `struct vio_pool` stores available and busy `struct pooled_vio` entries, a custom `vdo_wait_queue` for waiters, a backing buffer, and the owning thread ID.
- `pbn_from_vio_bio()` maps a VIO bio sector back to VDO physical block space, accounting for geometry bio offset except for the geometry block location.
- `vdo_create_bio()`, `create_multi_block_metadata_vio()`, `allocate_vio_components()`, `free_vio_components()`, and `free_vio()` manage VIO and bio allocation.
- `vdo_set_bio_properties()`, `vio_reset_bio()`, and `vio_reset_bio_with_size()` prepare block I/O against a given physical block and buffer.
- `make_vio_pool()`, `acquire_vio_from_pool()`, `return_vio_to_pool()`, `is_vio_pool_busy()`, and `free_vio_pool()` implement pooled VIO lifecycle.
- `vdo_count_bios()`, `vdo_count_completed_bios()`, `update_vio_error_stats()`, and `vio_record_metadata_io_error()` update statistics and rate-limited logs.

## Control Flow
Metadata VIO creation allocates a small `struct vio`, allocates a manually sized bio with inline vectors, initializes the completion, and binds caller data. Resetting a VIO bio clears the bio, assigns device/op/endio/sector metadata, and maps a 4 KiB-aligned buffer across bio vectors page by page. Pool acquisition either immediately moves an available pooled VIO to the busy list and invokes the waiter callback or queues the waiter until `return_vio_to_pool()` provides an entry. Completion accounting is called from VIO continuation/endio paths to update the correct statistics bucket.

## Dependencies
This file depends on Linux bio/block APIs, vmalloc/page conversion, ratelimit logging, and VDO-local memory allocation, assertions, logging, constants, I/O submitter definitions, wait queues, and the central `struct vdo` state.

## Integration Points
VDO metadata components use this file to create VIOs for geometry, super-block, journal, block-map, and other internal I/O. `vdo_set_bio_properties()` ties metadata I/O to configured bio-zone threads. The pool API integrates with `vdo_wait_queue` and callers that use `struct vdo_waiter` callbacks. Statistics feed the `struct atomic_statistics` fields later exposed by VDO status/reporting.

## Risks
The bio allocation code assumes VDO-owned bios with enough inline vectors and 4 KiB-multiple buffers; passing arbitrary bios or oversized buffers can break those assumptions. Pool operations assert thread affinity but do not use general locking, so cross-thread use is unsafe. `return_vio_to_pool()` hands a VIO directly to a waiter without decrementing busy count, making the busy/available accounting sensitive to the intended state machine. Sector/PBN translation must stay aligned with VDO geometry.

## Test/Build Signals
Built as part of `dm-vdo.o` under `CONFIG_DM_VDO`. Validation should include metadata read/write paths, multi-block metadata VIOs up to `MAX_BLOCKS_PER_VIO`, vmalloc and direct-memory buffers, pool exhaustion/waiter wakeups, forced I/O errors, and statistics deltas for reads, writes, discards, flushes, FUA, journal, and block-map traffic.
