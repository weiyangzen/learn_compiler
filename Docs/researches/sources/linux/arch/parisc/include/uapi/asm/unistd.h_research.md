# Research: sources/linux/arch/parisc/include/uapi/asm/unistd.h

## Purpose
Selects the generated PA-RISC syscall number table for 32-bit or 64-bit user space and publishes the gateway address constant.

## Important APIs/Data Structures
Important macros/constants include `_UAPI_ASM_PARISC_UNISTD_H_`, `LINUX_GATEWAY_ADDR`.

## Control Flow
The header is a preprocessor switch between `asm/unistd_64.h` and `asm/unistd_32.h`, followed by a fixed publication of `LINUX_GATEWAY_ADDR` for the PA-RISC user-space syscall gateway.

## Dependencies
Direct dependencies visible in the file include `asm/unistd_64.h`, `asm/unistd_32.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
This file integrates at the kernel/userspace ABI boundary. User-space libc headers, syscall wrappers, tracing tools, and kernel code that marshals PA-RISC ABI data all rely on the exact constants or layouts declared here.

## Risks
The main risk is ABI drift. Even small numeric or layout changes would break existing user-space binaries or tooling because these definitions are consumed outside the kernel tree.

## Test/Build Signals
Build signals are successful UAPI export and compilation by kernel and user-space consumers. Runtime validation comes indirectly from the syscalls or libc paths that use the constants or structures defined here.
