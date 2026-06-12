# Research: sources/linux/arch/mips/mti-malta/malta-dtshim.c

## Purpose
Rewrites or supplements the Malta device tree at boot. It adds memory information when absent and removes or rewires GIC-related nodes when hardware detection says the advertised interrupt topology is wrong.

## Important APIs/data structures
- `malta_scon()` infers the system controller type from revision IDs.
- `gen_fdt_mem_array()` creates one or two `<base,size>` memory ranges for Malta memory-map variants.
- `append_memory()` reads firmware env/cmdline memory sizes, detects the memory map, and adds `/memory` plus `linux,usable-memory`.
- `remove_gic()` checks CM/MSC hardware state and either enables GIC in hardware or nops the DT GIC node and retargets i8259 to the CPU interrupt controller.
- `malta_dt_shim(void *fdt)` is the top-level entry returning the original or rewritten FDT.

## Control flow
`malta_dt_shim()` validates and opens the supplied FDT into a private buffer, checks that the root compatible string starts with `mti,malta`, then appends memory data and sanitizes GIC-related nodes before packing the tree and returning the rewritten buffer. Memory synthesis prefers firmware-reported size, allows cmdline override, and handles different Malta memory maps explicitly.

## Dependencies
Uses libfdt APIs, firmware environment/cmdline helpers, Malta board definitions, CM/GCR probing, MM constants, and direct MMIO reads for ROCit and MSC detection.

## Integration points
Called from `plat_mem_setup()` in `malta-setup.c` before `__dt_setup_arch()`. Its output shapes the DT seen by the rest of the kernel on Malta systems.

## Risks
This file rewrites boot-critical DT content based on mixed firmware and hardware heuristics. Any mistake in memory-map math or interrupt-parent rewiring can cause boot-time memory loss or broken interrupts with little fallback.

## Test/build signals
The custom makefile include path for libfdt is a build signal. Runtime warnings and panics around FDT manipulation are the main observability points.
