# Research: sources/linux/include/asm-generic/seccomp.h

## Purpose
Provides generic seccomp mode and syscall-argument extraction hooks.

## Important APIs/Data Structures
- Inline functions: `Copyright`.
- Macros and aliases: `__NR_seccomp_read_32`, `__NR_seccomp_write_32`, `__NR_seccomp_exit_32`, `__NR_seccomp_sigreturn_32`, `__NR_seccomp_read`, `__NR_seccomp_write`, `__NR_seccomp_exit`, `__NR_seccomp_sigreturn`.

## Control Flow
Callers enter through the inline helpers (`Copyright()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_COMPAT`. Architecture-provided symbols can short-circuit defaults through guards such as `get_compat_mode1_syscalls`.

## Dependencies
- Includes: `<linux/unistd.h>`.
- Configuration symbols: `CONFIG_COMPAT`.

## Integration Points
It participates in ABI-facing entry or user-memory paths, so type sizes and fault handling are part of the contract. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_COMPAT`.
- Syscall ABI selftests, seccomp tests, and compat build coverage are important because most behavior is observed at process-entry boundaries.
