# Research: sources/linux/fs/eventfd.c

## Purpose

This file implements the Linux `eventfd` anonymous file descriptor. It provides a 64-bit counter with blocking/nonblocking read and write semantics, poll readiness, kernel-side signaling helpers, proc fdinfo output, and the `eventfd`/`eventfd2` syscalls.

## Important APIs/Data Structures

- `struct eventfd_ctx` holds the kref, waitqueue head, 64-bit counter, creation flags, and proc-visible id.
- `eventfd_signal_mask()` is the exported kernel-side non-sleeping counter increment and wakeup helper.
- `eventfd_ctx_put()`, `eventfd_fget()`, `eventfd_ctx_fdget()`, and `eventfd_ctx_fileget()` are exported helpers for other kernel subsystems that need to reference eventfd objects.
- `eventfd_ctx_do_read()` implements semaphore or full-counter read semantics under the waitqueue lock.
- `eventfd_ctx_remove_wait_queue()` atomically removes a wait entry and reads/resets the counter.
- `eventfd_fops` wires release, poll, read_iter, write, llseek, and optional fdinfo reporting.
- `do_eventfd()` backs both `SYSCALL_DEFINE2(eventfd2)` and `SYSCALL_DEFINE1(eventfd)`.

## Control Flow

- Creation validates `EFD_*` flags, allocates `eventfd_ctx`, initializes kref and waitqueue, stores the initial count, creates an anonymous inode file, allocates an ida id, and publishes the file descriptor.
- Reads require an 8-byte destination. If the count is zero, they return `-EAGAIN` for nonblocking/nowait or sleep interruptibly until count becomes nonzero. A successful read subtracts either one or the full count and wakes writers via `EPOLLOUT`.
- Writes require an 8-byte source and reject `ULLONG_MAX`. If adding the value would overflow past `ULLONG_MAX - 1`, they block unless nonblocking; otherwise they add the value and wake readers via `EPOLLIN`.
- Poll registers on the waitqueue and reports `EPOLLIN` when count is nonzero, `EPOLLERR` at `ULLONG_MAX`, and `EPOLLOUT` when at least one more userspace write can fit.
- Release wakes waiters with `EPOLLHUP` and drops the context reference.
- Kernel signaling increments count up to `ULLONG_MAX`, wakes waiters with caller-supplied mask, and guards against recursive eventfd wakeup paths using `current->in_eventfd`.

## Dependencies

- Anonymous inode, file descriptor allocation, kref, waitqueue, spinlock, poll, uio iterator, proc fdinfo, and ida APIs.
- UAPI flag compatibility with `O_CLOEXEC`, `O_NONBLOCK`, and `EFD_SEMAPHORE` is enforced by build-time checks.
- Other kernel subsystems consume the exported GPL symbols for notification and fd-to-context conversion.

## Integration Points

- Userspace integrates through `eventfd()`, `eventfd2()`, `read`, `write`, and `poll`/`epoll`.
- Kernel producers can call `eventfd_signal_mask()` to notify a userspace eventfd without sleeping.
- Kernel consumers can acquire contexts with `eventfd_ctx_fdget()` or `eventfd_ctx_fileget()` and release them with `eventfd_ctx_put()`.
- `/proc/<pid>/fdinfo/<fd>` can expose count, id, and semaphore mode when procfs is enabled.

## Risks

- Counter overflow semantics are intentionally different for userspace writes and kernel signaling. Writes reject `ULLONG_MAX` and block near overflow; kernel signaling can saturate to `ULLONG_MAX` and expose `EPOLLERR`.
- Wakeups are performed under the waitqueue lock; recursive eventfd signaling is guarded but callers with nested waitqueue callbacks must still honor `eventfd_signal_allowed()`.
- Poll readiness relies on ordering between `poll_wait()` and locked counter writes; weakening the lock/barrier relationship can miss wakeups.
- Reads copy to userspace after updating the counter; a copy fault returns `-EFAULT` after the counter has already been consumed.
- The ida id is optional for operation but must be freed on context destruction.

## Test/Build Signals

- Build signal: eventfd syscalls and exported symbols should compile with procfs enabled and disabled.
- Behavioral tests should cover semaphore and non-semaphore reads, blocking and nonblocking reads/writes, near-overflow writes, kernel-style saturation, poll readiness transitions, and release wakeups.
- Procfs signal: fdinfo should show `eventfd-count`, `eventfd-id`, and `eventfd-semaphore`.
- Concurrency tests should verify multiple readers/writers do not miss wakeups or corrupt the 64-bit count.
