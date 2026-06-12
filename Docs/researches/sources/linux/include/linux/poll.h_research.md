# Research: sources/linux/include/linux/poll.h

## Purpose
Defines kernel-side support for `poll()`, `select()`, and file `f_op->poll` implementations.

## Important APIs/data structures
Core types are `poll_queue_proc`, `poll_table`, `struct poll_table_entry`, and `struct poll_wqueues`. Helpers include `poll_wait()`, `poll_requested_events()`, `init_poll_funcptr()`, `file_can_poll()`, `vfs_poll()`, `poll_initwait()`, `poll_freewait()`, `select_estimate_accuracy()`, `core_sys_select()`, `poll_select_set_timeout()`, `mangle_poll()`, and `demangle_poll()`.

## Control flow
The syscall layer initializes `poll_wqueues`, drivers register wait queues through `poll_wait()`, readiness is returned as `__poll_t`, and wait entries are freed afterward. `vfs_poll()` returns `DEFAULT_POLLMASK` for files without a poll method.

## Dependencies
The header uses compiler annotations, ktime, wait queues, string helpers, file structures, user access types, and UAPI poll/eventpoll masks.

## Integration points
VFS file operations, epoll, select, device drivers, wait queues, and userspace ABI mask conversion depend on it.

## Risks
`poll_wait()` includes an ordering barrier paired with waiter checks; removing it risks missed wakeups. Stack allocation sizing constrains inline wait entries.

## Test/build signals
Build VFS and driver poll users. Runtime tests should cover files with and without poll ops, wait queue wakeups, timeout conversion, and POLL/EPOLL mask translation.
