# Research: sources/linux/arch/parisc/include/uapi/asm/perf_regs.h

## Purpose
Enumerates the PA-RISC register IDs exported to the perf subsystem.

## Important APIs/Data Structures
Notable data structures include `perf_event_parisc_regs`. Important macros/constants include `_UAPI_ASM_PARISC_PERF_REGS_H`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
The file mainly depends on the surrounding PA-RISC user ABI remaining stable and, where applicable, on generic UAPI headers that complete the type or constant set.

## Integration Points
This file integrates at the kernel/userspace ABI boundary. User-space libc headers, syscall wrappers, tracing tools, and kernel code that marshals PA-RISC ABI data all rely on the exact constants or layouts declared here.

## Risks
The main risk is ABI drift. Even small numeric or layout changes would break existing user-space binaries or tooling because these definitions are consumed outside the kernel tree.

## Test/Build Signals
Build signals are successful UAPI export and compilation by kernel and user-space consumers. Runtime validation comes indirectly from the syscalls or libc paths that use the constants or structures defined here.
