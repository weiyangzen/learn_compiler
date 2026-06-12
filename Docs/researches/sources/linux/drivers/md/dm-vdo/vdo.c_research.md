# Research: sources/linux/drivers/md/dm-vdo/vdo.c

## Purpose
`vdo.c` is the central lifecycle, state, persistence, and statistics implementation for the dm-vdo device. It creates a VDO instance from a `device_config`, formats or loads on-disk metadata, manages VDO worker threads, coordinates read-only and recovery transitions, saves geometry/super-block/component state, and exposes administrative helpers used by the dm-vdo target and lower VDO subsystems.

## Important APIs/Data Structures
- `vdo_make()`, `initialize_vdo()`, `vdo_destroy()`, and `finish_vdo()` allocate, initialize, register, tear down, and free a `struct vdo`.
- `initialize_thread_config()` and `uninitialize_thread_config()` derive `struct thread_config` IDs and per-zone thread arrays from `struct thread_count_config`.
- `vdo_make_thread()` creates per-thread `struct vdo_work_queue` instances and binds them into `vdo->threads`.
- `vdo_load_super_block()`, `vdo_save_geometry_block()`, `vdo_save_super_block()`, and `vdo_save_components()` manage asynchronous metadata I/O through embedded `struct vio` completions.
- Read-only control is handled by `struct read_only_notifier`, `struct read_only_listener`, `vdo_register_read_only_listener()`, `vdo_enter_read_only_mode()`, `vdo_allow_read_only_mode_entry()`, and `vdo_wait_until_not_entering_read_only_mode()`.
- Administrative/state APIs include `vdo_get_state()`, `vdo_set_state()`, `vdo_get_admin_state()`, `vdo_enter_recovery_mode()`, `vdo_set_compressing()`, and `vdo_fetch_statistics()`.

## Control Flow
Creation starts in `vdo_make()`, which allocates a `struct vdo`, initializes geometry and super-block VIOs, computes thread mapping, creates work queues and subsystem objects, optionally formats metadata, and registers the device in the global registry. Super-block loading and saving are completion-driven: a VIO is reset, submitted, and later resumes parent completions through endio callbacks and error handlers. Read-only entry is a multi-threaded transition: one thread initiates notifier state, work is queued to VDO threads to mark local state and notify listeners, and a parent completion is released after notification drains. Synchronous operations wrap the callback/completion model with a stack completion to support administrative callers.

## Dependencies
This file depends on VDO-local modules including admin state, completion, encodings, layout, block map, recovery journal, slab depot, packer, physical/logical/hash zones, flusher, statistics, thread registry, work queues, and VIO support. Kernel dependencies include device-mapper target structures, `dm-kcopyd`, block-device APIs, completions, atomics, lists, spinlocks, and mutexes.

## Integration Points
`vdo.c` integrates with the dm-vdo target through `vdo_make()`, `vdo_destroy()`, status/statistics fetches, backing device/name helpers, compression toggles, and read-only transitions. It integrates downward with metadata subsystems by constructing and saving geometry, super-block, layout, block-map, journal, slab, and packer state. `vdo_get_callback_thread_id()` and assertion helpers provide thread-affinity checks used by other VDO components.

## Risks
The code is highly stateful and callback-driven, so incorrect completion parentage, notifier state transitions, or thread IDs can deadlock administrative operations or leave listeners unnotified. Geometry and super-block offsets must remain consistent with `vio.c` PBN translation. Registry locking and lifecycle ordering are important because multiple `device_config` objects can reference a single VDO. Read-only entry intentionally propagates per-thread state asynchronously, so callers must use the provided wait/allow APIs instead of assuming global simultaneity.

## Test/Build Signals
This file is built through `drivers/md/dm-vdo/Makefile` when `CONFIG_DM_VDO` is enabled as part of `dm-vdo.o`. Useful validation signals are a kernel build with `CONFIG_DM_VDO`, dm-vdo target creation/destruction, format/load cycles, super-block read/write error injection, suspend/resume, compression message handling, statistics reads, and forced read-only/recovery transitions.
