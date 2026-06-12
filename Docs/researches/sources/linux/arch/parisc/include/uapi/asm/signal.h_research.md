# Research: sources/linux/arch/parisc/include/uapi/asm/signal.h

## Purpose
Defines the PA-RISC user-visible signal numbers, `sigset_t`, alternate-stack structure, and signal-action flag bits.

## Important APIs/Data Structures
Notable data structures include `siginfo`, `sigaltstack`. Important macros/constants include `_UAPI_ASM_PARISC_SIGNAL_H`, `SIGHUP`, `SIGINT`, `SIGQUIT`, `SIGILL`, `SIGTRAP`, `SIGABRT`, `SIGIOT`, `SIGSTKFLT`, `SIGFPE`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
Direct dependencies visible in the file include `asm-generic/signal-defs.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
This file integrates at the kernel/userspace ABI boundary. User-space libc headers, syscall wrappers, tracing tools, and kernel code that marshals PA-RISC ABI data all rely on the exact constants or layouts declared here.

## Risks
The main risk is ABI drift. Even small numeric or layout changes would break existing user-space binaries or tooling because these definitions are consumed outside the kernel tree.

## Test/Build Signals
Build signals are successful UAPI export and compilation by kernel and user-space consumers. Runtime validation comes indirectly from the syscalls or libc paths that use the constants or structures defined here.
