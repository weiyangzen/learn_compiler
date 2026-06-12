# Research: sources/linux/arch/parisc/include/uapi/asm/fcntl.h

## Purpose
Defines PA-RISC-specific file-control and open flag values layered on top of the generic fcntl ABI.

## Important APIs/Data Structures
Important macros/constants include `_PARISC_FCNTL_H`, `O_APPEND`, `O_CREAT`, `O_EXCL`, `O_LARGEFILE`, `__O_SYNC`, `O_SYNC`, `O_NONBLOCK`, `O_NOCTTY`, `O_DSYNC`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
Direct dependencies visible in the file include `asm-generic/fcntl.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
This file integrates at the kernel/userspace ABI boundary. User-space libc headers, syscall wrappers, tracing tools, and kernel code that marshals PA-RISC ABI data all rely on the exact constants or layouts declared here.

## Risks
The main risk is ABI drift. Even small numeric or layout changes would break existing user-space binaries or tooling because these definitions are consumed outside the kernel tree.

## Test/Build Signals
Build signals are successful UAPI export and compilation by kernel and user-space consumers. Runtime validation comes indirectly from the syscalls or libc paths that use the constants or structures defined here.
