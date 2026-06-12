# Research: sources/linux/arch/sparc/kernel/kernel.h

## Purpose
Acts as the local cross-file declaration hub for the SPARC kernel subtree. It gathers architecture-specific helper prototypes, exported globals, and a few inline helpers that many `arch/sparc/kernel` sources share.

## Important APIs/Data Structures
- Declares process/syscall entry points, unaligned-trap helpers, SMP interrupt clients, signal-return helpers, IRQ globals, timer init functions, and many platform-specific boot/IRQ entry points.
- On SPARC64 it provides `kimage_addr_to_ra()` to convert a kernel virtual address into a real address.
- Exposes external symbols from assembly such as trap tables, IRQ entry labels, and CPU startup trampolines on SPARC32.

## Control Flow
- Header only; no executable flow, but it defines the API surface that links local source files together.

## Dependencies
- Includes generic interrupt/ftrace headers plus several architecture headers such as `<asm/traps.h>`, `<asm/head.h>`, and `<asm/io.h>`.

## Integration Points
- Used throughout this subset by `ds.c`, IRQ code, KGDB, boot code, and other trap/CPU helpers.
- The inline real-address helper is directly used by code such as `ldom_reboot()` when passing kernel buffers to hypervisor interfaces.

## Risks
- Because this file centralizes many architecture-local declarations, stale prototypes or missing config guards can cause subtle cross-file breakage.
- Some declarations expose assembly-defined objects, so symbol/type drift is particularly risky.

## Test/Build Signals
- Build signal is broad: many SPARC kernel files include it, so prototype mismatches surface quickly.
- Runtime signals are indirect and depend on the many subsystems that consume these declarations.
