# Research: sources/linux/arch/alpha/include/asm/seccomp.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `seccomp.h` for in-kernel consumers.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_ALPHA_SECCOMP_H, SECCOMP_ARCH_NATIVE, SECCOMP_ARCH_NATIVE_NR, SECCOMP_ARCH_NATIVE_NAME`.

## Control Flow
- Macro definitions such as `_ASM_ALPHA_SECCOMP_H, SECCOMP_ARCH_NATIVE, SECCOMP_ARCH_NATIVE_NR, SECCOMP_ARCH_NATIVE_NAME` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm/unistd.h`.
- Includes `asm-generic/seccomp.h`.
- Includes `uapi/linux/audit.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_ASM_ALPHA_SECCOMP_H, SECCOMP_ARCH_NATIVE, SECCOMP_ARCH_NATIVE_NR`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
