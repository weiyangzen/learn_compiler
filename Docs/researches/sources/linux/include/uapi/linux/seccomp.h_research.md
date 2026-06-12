# Research: sources/linux/include/uapi/linux/seccomp.h

## Purpose
`seccomp.h` defines the secure computing userspace ABI for syscall filtering and user-space syscall notification. It is used by sandboxes, container runtimes, browsers, and tracing tools to restrict or broker system calls.

## Important APIs/Data Structures
The header exports seccomp modes, `SECCOMP_SET_MODE_*` operations, filter flags such as TSYNC, LOG, SPEC_ALLOW, NEW_LISTENER, TSYNC_ESRCH, and WAIT_KILLABLE_RECV, and return actions such as KILL_PROCESS, KILL_THREAD, TRAP, ERRNO, USER_NOTIF, TRACE, LOG, and ALLOW. `struct seccomp_data` is the BPF input record. User notification structures include `seccomp_notif_sizes`, `seccomp_notif`, `seccomp_notif_resp`, and `seccomp_notif_addfd`, with ioctls for receive, send, ID validation, addfd, and listener flags.

## Control Flow
Userspace installs a strict or BPF filter via the seccomp syscall. On each syscall, the kernel evaluates the filter and applies the encoded action. With user notification, a listener receives `seccomp_notif` records, decides whether to allow, deny, continue, or inject a file descriptor, and replies through the notification ioctls.

## Dependencies
The header depends on compiler annotations, Linux fixed-width types, and ioctl/BPF ABI conventions. Architecture syscall numbering and argument layout feed into `seccomp_data`.

## Integration Points
Integration points include container runtimes, seccomp policy compilers, ptrace/tracing tools, user-notification brokers, and kernel syscall entry paths.

## Risks
Incorrect action precedence or data masking can produce weaker sandboxing than intended. User-notification brokers must validate notification IDs to avoid time-of-check/time-of-use races and must treat `CONTINUE` as security-sensitive. New flags and actions require runtime probing for older kernels.

## Test/Build Signals
Signals include seccomp selftests, BPF filter install tests, action precedence checks, notification broker tests, addfd tests, TSYNC behavior across threads, and architecture-specific syscall argument validation.

