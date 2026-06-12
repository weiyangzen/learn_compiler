# Research: sources/linux/fs/signalfd.c

## Purpose
This file implements the `signalfd` and `signalfd4` syscalls. It exposes a process signal mask as an anonymous file descriptor that can be polled and read to dequeue pending signals as fixed-size `struct signalfd_siginfo` records.

## Important APIs/Data Structures
- `struct signalfd_ctx` stores the internal signal mask, inverted from the user-facing mask representation.
- `signalfd_fops` provides `poll`, `read_iter`, `release`, `llseek`, and optional proc fdinfo display.
- `signalfd_cleanup` wakes poll-free waiters when a sighand is torn down.
- `signalfd_copyinfo` maps `kernel_siginfo_t` layouts into the stable 128-byte userspace `signalfd_siginfo`.
- `do_signalfd4` creates or updates signalfd instances.
- Native and compat syscall wrappers validate mask size and import signal sets.

## Control Flow
`signalfd4` and `signalfd` copy a user signal mask, then call `do_signalfd4`. That helper validates flags, removes uncatchable `SIGKILL` and `SIGSTOP`, inverts the mask to match internal signal-selection semantics, and either creates a new anonymous inode file or updates an existing signalfd file's context under `siglock`.

`poll` registers on `current->sighand->signalfd_wqh`, then checks both thread-pending and shared-pending queues under `siglock`; any matching signal returns `EPOLLIN`. Reads divide the requested byte count by `sizeof(struct signalfd_siginfo)`, then repeatedly call `signalfd_dequeue`. The first dequeue may block unless the file or I/O control block is nonblocking; subsequent dequeues are forced nonblocking so a multi-record read returns available signals without sleeping again. Each dequeued signal is copied to the output iterator through `signalfd_copyinfo`.

## Dependencies
The implementation depends on signal queues and locking, anonymous inodes, file descriptor allocation, poll wait queues, `iov_iter`, proc fdinfo support, compat sigset conversion, and syscall/uaccess helpers.

## Integration Points
It integrates with `fs/select.c` through the file `->poll` method and `poll_wait`. It integrates with `/proc/<pid>/fdinfo` through `.show_fdinfo`, and with the generic fd table through anonymous inode creation and fd reuse. Signal delivery uses shared kernel signal dequeue logic.

## Risks
The code is task-relative: polling and reading operate on `current->sighand`, so fd sharing across tasks depends on current-task semantics. Locking around mask updates and dequeue must remain aligned with signal-core expectations. `signalfd_copyinfo` must track changes in `siginfo_t` layout while preserving the userspace ABI size. Blocking reads need correct wait queue removal and task state restoration on signals.

## Test/Build Signals
Runtime coverage should include creating a new signalfd, updating an existing fd, polling readiness, blocking and nonblocking reads, multi-signal reads, invalid sizes and flags, fd reuse errors, proc fdinfo `sigmask`, and compat syscalls under `CONFIG_COMPAT`.
