# Research: sources/linux/tools/testing/selftests/clone3/clone3_selftests.h

## Purpose
This header provides shared clone3 selftest definitions: the local clone3 argument structure, syscall number fallback, pointer conversion helper, syscall wrapper, and runtime support probe.

## Important APIs/Data Structures
It defines `ptr_to_u64()`, fallback `__NR_clone3`, `struct __clone_args`, `sys_clone3()`, and `test_clone3_supported()`. The struct includes fields for flags, pidfd, tids, exit signal, stack, TLS, `set_tid`, and cgroup fd.

## Control Flow
`sys_clone3()` flushes stdout/stderr before invoking `syscall(__NR_clone3, args, size)`. `test_clone3_supported()` intentionally calls clone3 with an invalid `exit_signal`; `ENOSYS` causes a skip, successful child creation is treated as a failure, and other errors mean the syscall exists.

## Dependencies
It depends on Linux scheduler types and constants, syscall and wait APIs, stdint, and `kselftest.h`.

## Integration Points
All clone3 tests include this header. The cgroup utility library also includes it to implement `clone_into_cgroup()` using `CLONE_INTO_CGROUP`.

## Risks
The local `struct __clone_args` must track kernel ABI layout used by the tests. The fallback syscall number is architecture-sensitive in general, though selftests commonly use it for supported architectures.

## Test/Build Signals
Compile success confirms required types and headers are present. Runtime support probing prints `clone3() syscall supported` or exits with kselftest skip/fail.
