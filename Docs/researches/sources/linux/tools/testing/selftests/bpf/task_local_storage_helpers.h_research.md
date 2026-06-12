# Research: sources/linux/tools/testing/selftests/bpf/task_local_storage_helpers.h

## Purpose
This header provides a portable inline wrapper for the `pidfd_open` syscall used by task local storage selftests.

## Important APIs/Data Structures
It defines `__NR_pidfd_open` when libc headers do not provide it, with an alpha-specific syscall number and a generic fallback. It exports `static inline int sys_pidfd_open(pid_t pid, unsigned int flags)`.

## Control Flow
The inline function simply calls `syscall(__NR_pidfd_open, pid, flags)` and returns the kernel result.

## Dependencies
It depends on `<unistd.h>`, `<sys/syscall.h>`, `<sys/types.h>`, and architecture syscall numbering.

## Integration Points
Task local storage tests include this header to create pidfds without depending on newer libc wrappers.

## Risks
The fallback syscall numbers must remain correct for supported architectures. The wrapper returns raw syscall errors through `-1` and `errno`, so callers must handle standard libc syscall semantics.

## Test/Build Signals
Build signal is successful compilation on systems with or without `__NR_pidfd_open`. Runtime signal is a valid pidfd for supported kernels or `-1` with `errno` for unsupported or invalid calls.
