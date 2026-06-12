# Research: sources/linux/arch/parisc/include/uapi/asm/bitsperlong.h

## Purpose
Chooses the PA-RISC user ABI word size and then defers to the generic bits-per-long helpers.

## Important APIs/Data Structures
Important macros/constants include `__ASM_PARISC_BITSPERLONG_H`, `__BITS_PER_LONG`, `__BITS_PER_LONG`.

## Control Flow
The control flow is a single ABI-width selection. `__LP64__` chooses 64-bit longs; otherwise the header fixes the ABI at 32-bit and then lets generic helpers derive related constants.

## Dependencies
Direct dependencies visible in the file include `asm-generic/bitsperlong.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
This file integrates at the kernel/userspace ABI boundary. User-space libc headers, syscall wrappers, tracing tools, and kernel code that marshals PA-RISC ABI data all rely on the exact constants or layouts declared here.

## Risks
The main risk is ABI drift. Even small numeric or layout changes would break existing user-space binaries or tooling because these definitions are consumed outside the kernel tree.

## Test/Build Signals
Build signals are successful UAPI export and compilation by kernel and user-space consumers. Runtime validation comes indirectly from the syscalls or libc paths that use the constants or structures defined here.
