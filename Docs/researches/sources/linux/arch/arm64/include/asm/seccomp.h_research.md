# Research: sources/linux/arch/arm64/include/asm/seccomp.h

## Purpose
This header ties seccomp’s architecture identification and compat syscall number aliases to arm64 and optional AArch32 compat execution.

## Important APIs/data structures
Key exports are the compat aliases `__NR_seccomp_*_32` under `CONFIG_COMPAT`, the generic include of `asm-generic/seccomp.h`, and architecture descriptors `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`, plus compat equivalents `SECCOMP_ARCH_COMPAT`, `SECCOMP_ARCH_COMPAT_NR`, and `SECCOMP_ARCH_COMPAT_NAME`.

## Control flow
There is no runtime control flow. Compile-time gating decides whether the compat syscall aliases and compat architecture descriptors are present.

## Dependencies
It depends on `asm/unistd_compat_32.h`, the audit architecture constants, and the generic seccomp header.

## Integration points
Generic seccomp filtering uses these architecture IDs and syscall-number counts to validate and apply filters. Compat execution paths rely on the 32-bit aliases so seccomp emulation matches the compat syscall table.

## Risks
If the audit architecture or compat syscall count constants drift, seccomp filters could match the wrong ABI. Because seccomp is security-sensitive, even small numbering mistakes matter.

## Test/build signals
Coverage comes from seccomp-enabled builds and runtime seccomp tests for both native and compat tasks. There are no internal checks in the header; failures appear as incorrect syscall filtering or audit architecture labeling.
