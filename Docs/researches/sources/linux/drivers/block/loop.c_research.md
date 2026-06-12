# Research: sources/linux/drivers/block/loop.c

## Purpose
`loop.c` implements Linux loopback block devices, which present a regular file or block device as a block disk. The file covers device creation/removal, binding a backing file, runtime reconfiguration, request execution, sysfs exposure, compatibility ioctls, and queue/worker management for file-backed I/O. Its main job is translating block requests from `/dev/loopN` into reads, writes, flushes, discards, and zeroing operations on the chosen backing object.

## Important APIs/Data Structures
- `enum { Lo_unbound, Lo_bound, Lo_rundown, Lo_deleting }` defines the device lifecycle. Many safety checks gate operations on this state.
- `struct loop_device` is the central object. It holds binding metadata (`lo_offset`, `lo_sizelimit`, `lo_flags`, `lo_backing_file`), queue/disk objects (`lo_queue`, `tag_set`, `lo_disk`), locking (`lo_mutex`, `lo_lock`, `lo_work_lock`), worker infrastructure, sysfs state, and block-device references.
- `struct loop_cmd` is the per-request blk-mq payload. It stores async I/O state, bio vectors, completion return code, and cgroup context that must follow the request into worker execution.
- Global device management uses `loop_index_idr`, `loop_ctl_mutex`, and `loop_validate_mutex`. These serialize device-number allocation, `/dev/loop-control` actions, and backing-file validation across loop-on-loop topologies.
- `lo_fops` and `loop_mq_ops` are the block-layer integration points. `lo_ioctl()` handles `LOOP_*` ioctls; `loop_queue_rq()` is the blk-mq submission hook and `lo_complete_rq()` is the completion hook.
- Configuration helpers such as `loop_configure()`, `loop_change_fd()`, `loop_clr_fd()`, `loop_set_status()`, `loop_set_block_size()`, and `loop_set_dio()` implement the public mutating control plane.
- Sysfs exposure is provided by `loop_attribute_group` with attributes for `backing_file`, `offset`, `sizelimit`, `autoclear`, `partscan`, and `dio`.

## Control Flow
- Module startup begins in `loop_init()`. It derives `part_shift` from `max_part`, validates major/minor space constraints, registers the `loop-control` misc device, registers the block major, and pre-creates `max_loop` devices through `loop_add()`.
- `loop_add()` allocates `struct loop_device`, assigns an id via `idr`, configures a blk-mq tag set, allocates a `gendisk`, initializes queue and worker state, and publishes the device with `add_disk()`. The disk is then visible through both the block namespace and `loop_index_idr`.
- Binding a backing file happens through `lo_ioctl()` on `LOOP_SET_FD` or `LOOP_CONFIGURE`, both of which call `loop_configure()`. That path validates the incoming file, upgrades claim ownership if needed, optionally serializes against loop-on-loop recursion with `loop_validate_mutex`, applies loop flags and readonly policy, creates a per-device workqueue, updates queue limits, fsyncs before possible direct-I/O usage, initializes sysfs, calculates size, transitions state to `Lo_bound`, emits a uevent, and optionally triggers partition scanning.
- Request submission enters through `loop_queue_rq()`. It rejects non-bound devices, classifies operations that can or cannot use AIO/direct I/O, captures cgroup context from the first bio, and enqueues work with `loop_queue_work()`.
- Worker execution flows through `loop_workfn()` or `loop_rootcg_workfn()` into `loop_process_work()`, then `loop_handle_cmd()`. That handler enforces readonly semantics, strips `REQ_NOWAIT`, associates cgroup context, and delegates the actual I/O translation to `do_req_filebacked()`. Completion is synchronous or async depending on the request type and direct-I/O path.
- Reconfiguration paths are explicit. `loop_change_fd()` swaps a readonly backing file after size validation and queue freezing; `loop_set_status()` can change offset/sizelimit/flags with queue freeze and optional partition rescan; `loop_set_block_size()` updates queue limits after syncing/invalidation; `loop_set_capacity()` recalculates size; `loop_set_dio()` toggles direct I/O after eligibility checks.
- Unbind/teardown is split between `loop_clr_fd()`, `lo_release()`, and `__loop_clr_fd()`. `LOOP_CLR_FD` sets `LO_FLAGS_AUTOCLEAR` and may move the device to `Lo_rundown`. Final close triggers `__loop_clr_fd()`, which drops the backing file, resets queue limits, invalidates the disk, removes sysfs state, emits media-change/uevent signals, and returns the state to `Lo_unbound`.
- Module teardown in `loop_exit()` unregisters the block major and misc device, removes every loop disk from the IDR, and destroys the IDR.

## Dependencies
- Block layer: `blk-mq`, `gendisk`, queue limits APIs, request operations, partition rescan helpers, `bd_prepare_to_claim()/bd_abort_claiming()`, and block device invalidation/sync helpers.
- VFS and MM: `struct file`, `read_iter`/`write_iter`, `vfs_getattr[_nosec]`, `vfs_fsync`, `fallocate`, page cache and GFP mask management, and direct-I/O capability checks.
- Device-model infrastructure: misc devices for `/dev/loop-control`, sysfs attributes for per-loop metadata, and kernel module parameters such as `max_loop`, `max_part`, and `hw_queue_depth`.
- Concurrency primitives: mutexes, spinlocks, IDR, timers, workqueues, AIO completion, and cgroup association hooks.
- ABI headers: `uapi/linux/loop.h` defines the userspace control surface consumed by `lo_ioctl()` and compat handling.

## Integration Points
- The file publishes the loop block major (`LOOP_MAJOR`) and the `loop-control` misc device, so userspace tools like `losetup` interact with both the block node and the control node.
- It integrates with the generic block layer as a stacking driver. Queue limits, discard/zeroing capabilities, readonly state, logical block size, and media-change events are derived from or synchronized with the backing file/device.
- It integrates with the VFS rather than talking to hardware. The backing object may be a regular file, filesystem file, or block device, and recursion checks explicitly support loop-on-loop configurations while preventing self-reference.
- Sysfs under the disk device is part of the public observability contract, exposing current binding metadata to userspace.
- Partition handling is optional and influenced by both the global `max_part` module parameter and per-device `LO_FLAGS_PARTSCAN`.

## Risks
- The file manages several concurrent state machines: device lifecycle (`Lo_*`), blk-mq queue freezing/unfreezing, worker assignment, async I/O completion, and loop-on-loop validation. Bugs in ordering can become use-after-free, stale backing-file access, or mis-synchronized queue state.
- `loop_validate_file()` relies on memory ordering (`rmb()`/`wmb()`) and the global validation mutex for recursive loop topologies. That area is easy to break during refactors.
- Direct-I/O handling is intentionally conditional and can be silently disabled when alignment or block-size requirements are not met. Behavior changes here can surprise userspace if reported flags and effective flags diverge.
- Several operations mutate queue limits or backing-file state while trying to avoid deadlocks with open mutexes, filesystem locks, and blk-mq internals. The comments already call out delicate locking protocol constraints.
- Autoclear and final-close cleanup are split across ioctl-time state changes and release-time execution. Regressions can leave devices stuck in rundown state, leak module references, or preserve stale sysfs/partition state.

## Test/Build Signals
- Build-time signal is successful compilation as the loop block driver with its module parameters, misc device, blk-mq hooks, and optional compat support enabled.
- Initialization/runtime signals include successful registration of `/dev/loop-control`, loop major registration, and creation of the preallocated `loopN` disks from `loop_init()`.
- Functional validation should cover `LOOP_SET_FD`/`LOOP_CONFIGURE`, read/write I/O, readonly enforcement, `LOOP_CHANGE_FD`, `LOOP_CLR_FD` autoclear behavior, partition scanning with `max_part` and `LO_FLAGS_PARTSCAN`, direct-I/O enable/disable, and compat ioctls.
- Because the file derives capabilities from the backing object, meaningful testing needs variation across regular files, block devices, filesystems with and without `STATX_DIOALIGN`, discard/zeroing support, and nested loop-device setups.
