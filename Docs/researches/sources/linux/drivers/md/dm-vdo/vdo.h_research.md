# Research: sources/linux/drivers/md/dm-vdo/vdo.h

## Purpose
`vdo.h` declares the central in-memory VDO device model and the public APIs used by dm-vdo target code and VDO subsystems. It defines thread mapping, read-only notification, atomic statistics, embedded metadata VIO holders, administrator state, and the main `struct vdo` object.

## Important APIs/Data Structures
- `struct vdo` owns the device configuration, worker threads, state, metadata layout, block map, recovery journal, slab depot, packer, zones, I/O submitter, data VIO pool, administrator, statistics, registry entries, geometry, and compression contexts.
- `struct vdo_thread` records per-thread queue, thread ID, local read-only flag, listeners, and registered-thread data.
- `struct thread_config` maps admin, journal, packer, dedupe, bio-ack, CPU, logical-zone, physical-zone, hash-zone, and bio-zone roles to thread IDs.
- `struct read_only_notifier`, `struct read_only_listener`, and `enum notifier_state` define the read-only notification protocol.
- `struct atomic_statistics` and `struct atomic_bio_stats` hold concurrent VDO counters.
- Public APIs include lifecycle (`vdo_make()`, `vdo_destroy()`), persistence (`vdo_load_super_block()`, `vdo_save_components()`), state (`vdo_get_state()`, `vdo_set_state()`), read-only/recovery, statistics, compression, thread assertions, and physical-zone lookup.

## Control Flow
The header establishes the object graph used by `vdo.c` and neighboring modules. Callers create a VDO with `vdo_make()`, then interact through state, persistence, statistics, and administrative helpers. Components that need read-only callbacks register `read_only_listener` entries on the appropriate VDO thread. Work that must obey thread affinity uses the exported thread IDs and assertion helpers.

## Dependencies
The header includes kernel atomics, block types, completions, `dm-kcopyd`, lists, spinlocks, and VDO-local headers for admin state, encodings, funnel work queues, packer, physical zones, statistics, thread registry, and shared types. It forward-declares several subsystems to keep consumers from needing every implementation header.

## Integration Points
This is the contract between the central VDO instance and VDO modules such as VIO handling, block map, slab depot, packer, zones, flusher, and dm-vdo target code. `vdo_uses_bio_ack_queue()` is an inline helper used by I/O paths to select bio acknowledgment behavior. Thread assertion APIs support defensive checks throughout VDO code.

## Risks
Because `struct vdo` is broad and shared, changes to field layout or ownership can break many modules. Per-thread read-only flags are intentionally not synchronized globally, so external code must not read them as a single instant global truth. Atomic counters prevent torn updates but not semantic races in how events are counted. Thread arrays in `thread_config` require consistent allocation/free and valid zone counts.

## Test/Build Signals
This header is compiled into the dm-vdo object set when `CONFIG_DM_VDO` is enabled. Good build signals are all dm-vdo translation units compiling against the declarations, sparse/compile warnings for incomplete types or incompatible callbacks, and runtime target tests that exercise lifecycle, read-only listeners, statistics, and thread-affinity assertions.
