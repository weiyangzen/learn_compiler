# Research: sources/linux/arch/sh/kernel/relocate_kernel.S

## Purpose
Relocation stub used by SH kexec to copy or swap destination pages and then jump into the new kernel.

## Important APIs/Data Structures
- Primary surface is defined by the included architecture/kernel headers and static data in this file.

## Control Flow
The entry point receives the page list, reboot buffer, start address, and optional control page. It iterates relocation entries, copies or swaps pages depending on the jump mode, and exposes relocate_new_kernel_end/size symbols so the C kexec code can copy the blob into executable memory before invoking it.

## Dependencies
- Included headers indicate dependencies on `linux/linkage.h`, `asm/addrspace.h`, `asm/page.h`.

## Integration Points
Called exclusively from machine_kexec.c after being copied into a reboot buffer. It is the final stage between the old kernel and the new image.

## Risks
Any mistake here corrupts the new image after the old kernel has already relinquished control. The swap path is especially delicate because it preserves source contents for kexec-jump style scenarios.

## Test/Build Signals
- Build signals are the exported stub boundary symbols and successful assembly. Runtime signal is a complete and correct kexec handoff into the new kernel image.
- Assembly-specific signal: the named ENTRY labels must assemble and link at the expected addresses.
