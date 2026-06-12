# Research: sources/linux/drivers/nvme/host/multipath.c

## Purpose

`multipath.c` implements native NVMe multipath namespace-head devices. It chooses paths across controllers in a subsystem, requeues or fails I/O when paths are unavailable, tracks ANA states, exposes multipath sysfs attributes, creates namespace-head block/char devices, and coordinates delayed removal of multipath heads.

## Important APIs/Data Structures

- Module parameters: `multipath`, `multipath_always_on`, and `iopolicy` control whether native multipath is enabled and whether path selection uses NUMA, round-robin, or queue-depth policy.
- Namespace-head state comes from `struct nvme_ns_head` in `nvme.h`: path list, SRCU, head disk, current path array, requeue list/work, delayed removal work, flags, and delayed removal seconds.
- Controller ANA state comes from `struct nvme_ctrl`: `ana_log_buf`, `ana_log_size`, `ana_lock`, `anatt_timer`, `ana_work`, ANA capability fields, and queue-depth counter `nr_active`.
- Exported lifecycle/control functions include `nvme_mpath_alloc_disk`, `nvme_mpath_add_disk`, `nvme_mpath_remove_disk`, `nvme_mpath_put_disk`, `nvme_mpath_init_ctrl`, `nvme_mpath_init_identify`, `nvme_mpath_update`, `nvme_mpath_stop`, and `nvme_mpath_uninit`.
- Path-selection helpers include `nvme_find_path`, `nvme_numa_path`, `nvme_round_robin_path`, `nvme_queue_depth_path`, and `__nvme_find_path`.
- Block and char device operations are provided by `nvme_ns_head_ops` and `nvme_ns_head_chr_fops`.
- Sysfs attributes include subsystem `iopolicy` plus per-path `ana_grpid`, `ana_state`, `queue_depth`, `numa_nodes`, and head `delayed_removal_secs`.

## Control Flow

- Startup policy is set by module parameters. `multipath_always_on` forces `multipath = true`; `iopolicy` is parsed as `numa`, `round-robin`, or `queue-depth`.
- `nvme_mpath_alloc_disk()` initializes head locks/work/requeue state and, when policy and namespace uniqueness allow, allocates the namespace-head disk, suppresses immediate partition scanning, names it `nvme%dn%d`, and takes an initial head reference.
- `nvme_mpath_add_disk()` updates a path's ANA group/state. If ANA is supported it looks up the group in the cached ANA log or schedules ANA work; otherwise it marks the path optimized and live. Live paths call `nvme_mpath_set_live()`, which adds the head disk once, creates the head char device, adds sysfs links to path disks, seeds current paths for optimized states, and requeues pending I/O.
- The head submit path `nvme_ns_head_submit_bio()` splits to queue limits, takes the head SRCU lock, chooses a path, remaps the bio to that path disk with `REQ_NVME_MPATH`, and submits it. If no usable path exists but a path may recover, the bio is queued on `requeue_list`; otherwise it fails.
- Failover from a completed request uses `nvme_failover_req()`: clear cached current path, schedule ANA reread for ANA errors, move request bios back to the head disk, steal them to the head requeue list, complete the failed request, and schedule requeue work.
- Path selection skips disabled paths and prefers optimized ANA state over non-optimized. NUMA caches nearest paths per node, round-robin advances through usable paths, and queue-depth picks the controller with the smallest active count while maintaining optimized preference.
- ANA work reads the ANA log, validates each group descriptor, updates namespace ANA state for listed NSIDs, and starts or deletes the ANATT timer depending on groups in change state. ANATT timeout resets the controller.
- Removal either immediately removes the head disk/cdev after the last path goes away or schedules delayed removal when `delayed_removal_secs` is non-zero. Requeue work is forced after disk-live clear so queued I/O can fail.
- Sysfs policy changes clear cached current paths across subsystem controllers and schedule requeue work so future I/O uses the new policy.

## Dependencies

- `nvme.h` supplies namespace, namespace-head, subsystem, controller, ANA, request, and helper declarations used throughout this file.
- Block layer APIs: stacked queue limits, disk allocation/add/delete, bio remapping, queue freeze/unfreeze, I/O accounting, partition scan, zoned reporting, persistent reservations, and request polling hooks.
- Kernel concurrency primitives: SRCU, RCU pointer assignment/dereference, mutexes, spinlocks, workqueues, delayed work, timers, atomics, module references, and ratelimited logging.
- NVMe admin/log helpers: `nvme_get_log`, `nvme_reset_ctrl`, namespace unique-id/zone helpers, controller state helpers, and ANA status constants.
- Sysfs/kobject helpers for attributes and links from namespace-head disks to path disks.

## Integration Points

- NVMe namespace discovery calls the mpath allocation/add/remove helpers when constructing or tearing down namespace heads and paths.
- NVMe core completion paths call `nvme_mpath_start_request()` and `nvme_mpath_end_request()` through `nvme_start_request()` to account I/O stats and queue-depth policy active counts.
- `ioctl.c` uses `nvme_find_path()` for namespace-head ioctls and io_uring passthrough.
- Path devices expose ANA and policy-related sysfs attributes, while head disks expose the multipath block device and delayed-removal knob.
- ANA support is initialized during Identify through `nvme_mpath_init_identify()` and refreshed by controller AEN/update paths via `nvme_mpath_update()` or queued ANA work.

## Risks

- Path selection and bio requeueing depend on SRCU-protected path lists and RCU current-path pointers. Incorrect locking can select freed paths or miss live paths.
- `nvme_available_path()` distinguishes no usable path from no recoverable path. Mistakes here can either fail transient outages or requeue forever.
- Queue-depth policy relies on `nr_active` increments/decrements paired around multipath requests. Missing decrement paths distort load balancing.
- ANA log parsing validates offsets and descriptor values but trusts the controller-provided group count and NSID ordering enough to iterate; malformed logs intentionally reset/fail rather than continue blindly.
- Delayed removal holds a module reference while pending. Failing to release it in remove work would pin the module.
- Sysfs link creation uses flags to avoid duplicate links; races around disk addition/removal can otherwise produce noisy sysfs warnings or stale links.

## Test/Build Signals

- Build signal: this file is active only with `CONFIG_NVME_MULTIPATH`; `nvme.h` provides no-op stubs otherwise.
- Policy signal: module parameter and subsystem sysfs writes change `iopolicy`, clear cached paths, and later I/O follows NUMA, round-robin, or queue-depth behavior.
- I/O signal: bios submitted to the head disk remap to live path disks, set `REQ_NVME_MPATH`, and produce head-level I/O accounting.
- Failover signal: ANA path errors schedule ANA log rereads, clear current paths, and requeue bios through `requeue_work`.
- ANA signal: valid logs update `ana_state`/`ana_grpid`; change-state groups arm the ANATT timer; timeout resets the controller.
- Removal signal: last-path removal either deletes the head immediately or waits for `delayed_removal_secs`, and queued I/O is drained or failed after disk-live is cleared.
