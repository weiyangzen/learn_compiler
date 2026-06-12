# Research: sources/linux/arch/parisc/include/uapi/asm/termbits.h

## Purpose
Defines the PA-RISC termios flag bits, baud values, and tty structure layouts.

## Important APIs/Data Structures
Notable data structures include `termios`, `termios2`, `ktermios`. Important macros/constants include `__ARCH_PARISC_TERMBITS_H__`, `NCCS`, `VINTR`, `VQUIT`, `VERASE`, `VKILL`, `VEOF`, `VTIME`, `VMIN`, `VSWTC`.

## Control Flow
This is a static ABI header, so the only control flow is structural: the file first defines the termios container layouts, then fixes the control-character indexes, and finally binds the input, output, control, and local flag bits to their userspace numeric values.

## Dependencies
Direct dependencies visible in the file include `asm-generic/termbits-common.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
This file integrates at the kernel/userspace ABI boundary. User-space libc headers, syscall wrappers, tracing tools, and kernel code that marshals PA-RISC ABI data all rely on the exact constants or layouts declared here.

## Risks
The main risk is ABI drift. Even small numeric or layout changes would break existing user-space binaries or tooling because these definitions are consumed outside the kernel tree.

## Test/Build Signals
Build signals are successful UAPI export and compilation by kernel and user-space consumers. Runtime validation comes indirectly from the syscalls or libc paths that use the constants or structures defined here.
