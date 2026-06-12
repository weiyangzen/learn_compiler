# Research: sources/linux/drivers/android/binder.c

## Purpose

This file is the core C implementation of the Android Binder IPC driver. It owns the character-device lifecycle, transaction marshaling and dispatch, per-process and per-thread bookkeeping, deferred teardown, debugfs reporting, and driver-wide globals such as process/device registries and transaction logs.

## Important APIs/Data Structures

- `struct binder_proc`, `struct binder_thread`, `struct binder_node`, `struct binder_ref`, and `struct binder_transaction` are the central runtime objects. The file manages their creation, reference transitions, queues, and destruction.
- The locking contract at the top of the file is critical: `proc->outer_lock`, then `node->lock`, then `proc->inner_lock`. Many helper names encode required lock state via suffixes like `_olocked`, `_nilocked`, and `_ilocked`.
- File operations are exposed through `binder_fops` with `.open = binder_open`, `.mmap = binder_mmap`, `.poll = binder_poll`, `.unlocked_ioctl = binder_ioctl`, `.flush = binder_flush`, and `.release = binder_release`.
- Transaction observability is built around `binder_transaction_log`, `binder_transaction_log_entry`, `binder_stats`, and debugfs show functions such as `state_show`, `stats_show`, and `transaction_log_show`.
- Deferred cleanup is coordinated by `binder_deferred_list`, `binder_deferred_lock`, `enum binder_deferred_state`, `binder_defer_work`, and the workqueue callback `binder_deferred_func`.

## Control Flow

- Module/device startup runs through `binder_init()`. It initializes allocator shrinker support, debugfs files, optional static binder devices from `binder_devices_param`, netlink reporting, and binderfs integration.
- Opening `/dev/binder` or a binderfs device enters `binder_open()`, which allocates a `binder_proc`, initializes locks and allocator state, attaches the process to a `binder_device` context, and registers it in the global `binder_procs` list.
- Userspace interaction is centered on `binder_ioctl()`. `BINDER_WRITE_READ` delegates to `binder_ioctl_write_read()`, which first consumes outbound commands via `binder_thread_write()` and then produces inbound work via `binder_thread_read()`.
- `binder_transaction()` is the main send path. It resolves a target node or reply destination, allocates a target buffer, copies user payload and offsets, translates embedded Binder objects and file descriptors, and queues work to the destination process or thread. It also records extended errors and failed-transaction log entries on any unwind path.
- `binder_thread_read()` is the main receive path. It selects work from `thread->todo` or `proc->todo`, converts work items into `BR_*` protocol messages, applies deferred fd fixups, hands buffers to userspace, and updates thread transaction stacks for synchronous calls.
- `binder_release()` and `binder_flush()` do not tear everything down inline. They mark deferred work, and `binder_deferred_func()` later runs `binder_deferred_flush()` or `binder_deferred_release()` to wake waiters, release threads, drop nodes/refs, and finally free the `binder_proc`.

## Dependencies

- Linux kernel facilities: misc devices, debugfs, rbtree, wait queues, workqueues, task work, `uaccess`, namespaces, security hooks, spinlocks/mutexes, and scheduler APIs.
- Binder-specific internal headers: `binder_internal.h`, `binder_trace.h`, and `binder_netlink.h`.
- UAPI contracts from `<uapi/linux/android/binder.h>` define the `BC_*` and `BR_*` protocol and userspace-visible structs.
- Binder allocator helpers such as `binder_alloc_new_buf`, `binder_alloc_copy_user_to_buffer`, `binder_alloc_mmap_handler`, and `binder_alloc_free_buf` are consumed heavily but implemented elsewhere.

## Integration Points

- Userspace Binder runtimes integrate via `ioctl(BINDER_WRITE_READ)`, `mmap`, `poll`, and the auxiliary ioctls handled in `binder_ioctl()` such as context-manager registration, freeze control, and extended-error retrieval.
- The allocator subsystem is tightly coupled: transaction delivery depends on target-process buffer allocation and cleanup, while `binder_mmap()` exposes the backing address space.
- LSM hooks such as `security_binder_transaction()` and `security_binder_set_context_mgr()` gate cross-process calls and context-manager ownership.
- binderfs and debugfs expose operational state for tooling and debugging, and the netlink family reports selected Binder events such as spam suspicion or frozen-queue conditions.

## Risks

- Lock ordering mistakes are high-impact. The file relies on multiple nested locks plus temporary refs to avoid races between queue manipulation, node/ref teardown, and debug printing.
- Transaction unwind logic is complex. `binder_transaction()` has many labeled error exits, and missing one cleanup step could leak refs, buffers, fd reservations, or stale work items.
- Deferred fd close exists because closing during `binder_ioctl()` is unsafe with `fdget()` semantics. Any change to that flow risks use-after-free or task-work ordering bugs.
- Teardown is intentionally asynchronous. Callers that assume `flush` or `release` synchronously destroys all process state would be wrong.
- Freeze and spam-detection paths add alternative queueing behavior, so delivery semantics differ across normal, frozen, and oneway-heavy workloads.

## Test/Build Signals

- Build signal: this file is registered through `device_initcall(binder_init)` and exports `binder_fops`, so successful kernel compilation and device registration are the first sanity checks.
- Runtime signal: debugfs outputs `binder/state`, `binder/stats`, `binder/transactions`, and transaction logs provide direct evidence that queueing, refs, and buffer accounting are behaving as expected.
- Behavioral signal: `BINDER_VERSION`, `BINDER_SET_CONTEXT_MGR`, `BINDER_WRITE_READ`, freeze ioctls, and `BINDER_GET_EXTENDED_ERROR` exercise distinct control paths.
- Failure signal: many user-visible issues surface as `BR_FAILED_REPLY`, `BR_DEAD_REPLY`, `BR_FROZEN_REPLY`, or thread extended errors rather than plain errno, so tracing only syscall return codes is insufficient.
