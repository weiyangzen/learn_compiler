# Research: sources/linux/tools/testing/selftests/kvm/include/kvm_syscalls.h

## Purpose
Centralizes syscall wrappers used by KVM selftests, providing assertion-on-failure variants and direct syscall definitions where libc wrappers may be absent.

## Important APIs/data structures
Variadic macro machinery `MAP_ARGS*`, `DECLARE_ARGS`, and `UNPACK_ARGS`; `KVM_SYSCALL_DEFINE()`; `__KVM_SYSCALL_DEFINE()`; wrappers for `mmap`, `dup`, `munmap`, `close`, `fallocate`, `ftruncate`, and `madvise`.

## Control flow
Wrapper calls issue libc or `syscall(__NR_name, ...)`, then use `TEST_ASSERT` with `__KVM_SYSCALL_ERROR` formatting for deterministic failure messages.

## Dependencies
Requires `sys/syscall.h` and the including translation unit to have test utility definitions and syscall prototypes in scope.

## Integration points
Used by `kvm_util.h`, NUMA helpers, and memory backing code to avoid repetitive errno checks.

## Risks
Macro argument counts must match syscall signatures. `mmap` has custom handling because its failure return is `MAP_FAILED`, not a negative errno.

## Test/build signals
Compile failures indicate missing syscall numbers or prototypes; runtime assertion output should include syscall name, return code, errno, and strerror.
