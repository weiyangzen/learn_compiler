# Research: sources/linux/fs/orangefs/waitqueue.c

## Purpose

This file implements the in-kernel OrangeFS request waitqueue path. It submits OrangeFS operations to the userspace client queue, waits for matching downcalls, handles daemon absence, purge/retry behavior, interruption, timeout, and cancellation of in-progress operations.

## Important APIs/Data Structures

- `service_operation(struct orangefs_kernel_op_s *op, const char *op_name, int flags)` is the central synchronous upcall/downcall service API.
- `purge_waiting_ops()` marks all queued requests as purged when userspace is closing.
- `orangefs_cancel_op_in_progress()` converts an in-progress I/O operation into a cancel request for the original tag.
- `wait_for_matching_downcall()` waits on the operation completion and returns success, retry, interrupt, timeout, or I/O failure.
- `orangefs_clean_up_interrupted_operation()` marks an op as given up and removes it from whichever queue/hash owns it.
- Shared structures include `orangefs_request_list`, `orangefs_request_list_lock`, `orangefs_request_list_waitq`, `orangefs_htable_ops_in_progress`, and per-op `op->lock`, `op->waitq`, state bits, and list linkage.

## Control Flow

`service_operation()` stamps the current process IDs into the upcall, optionally takes `orangefs_request_mutex`, initializes operation status, marks the operation waiting, links it into the request list, wakes the userspace device waitqueue, and releases the mutex. If the daemon is not in service, it switches from infinite waiting to a timeout except for unmount.

It then waits for completion. A serviced operation has its downcall status normalized to Linux errno and returned. A timeout or interrupt triggers cleanup. A purged operation can return `-EAGAIN` until the retry count is exhausted; non-shared-memory operations may be retried internally, while shared-memory operations return to the caller for retry. Cancellation reuses an operation by clearing upcall/downcall payloads, assigning `ORANGEFS_VFS_OP_CANCEL`, generating a new tag, and queueing it only if the daemon is in service.

## Dependencies

The file depends on `protocol.h`, `orangefs-kernel.h`, and `orangefs-bufmap.h`. It uses Linux mutexes, spinlocks, completions, wait queues, killable/interruptible waits, list operations, and signal state checks. It depends on OrangeFS operation state helpers, daemon service-state checks, tag generation, operation names, timeout settings, and errno normalization.

## Integration Points

All listed OrangeFS operation producers call `service_operation()` after filling upcall payloads. `super.c` uses priority/no-mutex flags for remount replay. `orangefs-utils.c` uses writeback and interruptible flags for getattr/setattr. `xattr.c` uses normal interruptible behavior for xattr upcalls. The device request path consumes `orangefs_request_list` and completes `op->waitq` with matching downcalls.

## Risks

This is concurrency-critical code. Incorrect state transitions can leave operations on the request list or in-progress hash, double-remove list entries, or miss completions. The cleanup path handles operations caught while userspace is copying, waiting, or in progress; each state has different locking requirements. Retry behavior differs for shared-memory I/O operations. Timeout behavior when the daemon is absent must not block unmount indefinitely.

## Test/Build Signals

Build signals require operation state helpers and global queues to match declarations. Runtime signals include successful blocking operations, daemon restart/purge retry behavior, interruptible mount option behavior, operation timeout when userspace is absent, clean unmount with pending requests, and cancellation of in-progress I/O operations without leaked buffer slots.
