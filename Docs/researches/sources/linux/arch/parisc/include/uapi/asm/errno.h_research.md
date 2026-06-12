# Research: sources/linux/arch/parisc/include/uapi/asm/errno.h

## Purpose
Publishes the PA-RISC user-visible errno numbering, including HP-UX-compatible values and Linux extensions.

## Important APIs/Data Structures
Important macros/constants include `_PARISC_ERRNO_H`, `ENOMSG`, `EIDRM`, `ECHRNG`, `EL2NSYNC`, `EL3HLT`, `EL3RST`, `ELNRNG`, `EUNATCH`, `ENOCSI`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
Direct dependencies visible in the file include `asm-generic/errno-base.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
This file integrates at the kernel/userspace ABI boundary. User-space libc headers, syscall wrappers, tracing tools, and kernel code that marshals PA-RISC ABI data all rely on the exact constants or layouts declared here.

## Risks
The main risk is ABI drift. Even small numeric or layout changes would break existing user-space binaries or tooling because these definitions are consumed outside the kernel tree.

## Test/Build Signals
Build signals are successful UAPI export and compilation by kernel and user-space consumers. Runtime validation comes indirectly from the syscalls or libc paths that use the constants or structures defined here.
