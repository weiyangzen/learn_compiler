# Research: sources/linux/arch/xtensa/include/asm/unistd.h

## Purpose
- Wraps the Xtensa syscall-number table with architecture feature flags expected by generic Linux syscall plumbing.

## Important APIs/Data Structures
- `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_UTIME32`, `__ARCH_WANT_SYS_GETPGRP`, and `NR_syscalls`.

## Control Flow
- The file primarily selects legacy-generic syscall helpers and aliases `NR_syscalls` to the generated `__NR_syscalls` constant.

## Dependencies
- Depends on the UAPI Xtensa syscall table header.

## Integration Points
- Consumed by generic syscall wrappers, audit, seccomp, and arch syscall dispatch code.

## Risks
- The `__ARCH_WANT_*` set directly changes which generic syscall entry points get built; removing a flag can create ABI regressions without local code changes.

## Test/Build Signals
- Build signal is successful syscall-table generation and arch syscall compilation.
