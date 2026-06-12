# Research: sources/linux/arch/arm64/include/asm/unistd.h

## Purpose
- Defines ARM64 syscall-selection macros for the kernel view of the ABI and wires the architecture to the generated 64-bit syscall number table.

## Important APIs/data structures
- Compatibility feature macros such as `__ARCH_WANT_COMPAT_STAT`, `__ARCH_WANT_SYS_FORK`, and related flags tell generic syscall code which legacy entry points ARM64 still wants.
- `__ARM_NR_COMPAT_BASE` and the private compat SVC values reserve ARM-specific compat syscall numbers.
- `NR_syscalls` aliases `__NR_syscalls` from the generated `asm/unistd_64.h` header.

## Control flow
- This header is compile-time only: the preprocessor emits optional compat capability flags, includes `asm/unistd_64.h`, and exposes the resulting count macro.

## Dependencies
- Depends on `CONFIG_COMPAT` and the generated `asm/unistd_64.h` syscall number list.

## Integration points
- Consumed by ARM64 syscall dispatch code, vDSO syscall fallback helpers, and any kernel code that needs symbolic syscall numbers.

## Risks
- Changing the wanted legacy macros alters which generic compat syscalls are built, which can produce ABI regressions even without changing dispatch code.

## Test/build signals
- Build signal is the generated syscall header resolving correctly and ARM64 syscall compilation succeeding with or without `CONFIG_COMPAT`.
