# Research: sources/linux/tools/testing/selftests/pidfd/pidfd.h

## Purpose
Provides shared pidfd selftest definitions, syscall wrappers, fallback constants, pidfd info structures, and utility helpers.

## Important APIs/Data Structures
Defines fallback syscall numbers and flags for pidfd, clone3, PIDFS ioctls, `PIDFD_INFO_*`, `PIDFD_SELF*`, `FD_PIDFS_ROOT`, `struct pidfd_info`, result constants `PIDFD_PASS` through `PIDFD_XFAIL`, and helpers such as `wait_for_pid()`, `sys_pidfd_open()`, `sys_pidfd_send_signal()`, `sys_pidfd_getfd()`, `sys_memfd_create()`, `create_child()`, `read_nointr()`, `write_nointr()`, and `sys_execveat()`.

## Control Flow
The header supplies inline wrappers that call raw syscalls and normalize repeated wait or interrupted IO behavior. `create_child()` builds a `clone3()` argument block with `CLONE_PIDFD`.

## Dependencies
Depends on Linux UAPI headers, kselftest output helpers, `../clone3/clone3_selftests.h`, syscall availability, and libc headers after undefining some scheduler constants to avoid duplicate warnings.

## Integration Points
Used by pidfd tests and PID namespace tests as the shared compatibility layer for new kernel APIs.

## Risks
Fallback constants must track kernel UAPI. `wait_for_pid()` only accepts normally exited children, so signaled exits are treated as failures unless tests use another wait path.

## Test/Build Signals
Successful compilation across older userspace headers indicates the fallback definitions cover the needed APIs. Runtime wrappers surface syscall support through errno checks in individual tests.
