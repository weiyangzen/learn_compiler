# Research: sources/linux/arch/arm/mach-spear/Makefile

## Purpose
This Makefile maps SPEAr family configuration symbols to the actual object files for restart, timers, SMP support, hotplug, common family code, DMA routing helpers, and machine descriptors. It is the build-time composition layer for the entire directory.

## Important APIs/Data Structures
Important elements are `obj-y := restart.o time.o`, the `smp-$(CONFIG_SMP)` and `smp-$(CONFIG_HOTPLUG_CPU)` lists, and the per-family object lists such as `spear13xx.o $(smp-y)` or `pl080.o` for 3xx/6xx. `CFLAGS_hotplug.o += -march=armv7-a` is a notable per-file build override.

## Control Flow
All control flow is compile-time selection. Common restart/timer code is always linked, SPEAr13xx pulls in SMP/hotplug support, while older families pull in their DMA mux helper and family-common files based on architecture config.

## Dependencies
It depends on the Kconfig family symbols, on per-family common files elsewhere in the tree, and on the named sources in this subset exporting the expected machine descriptors and helpers. The hotplug CFLAGS override reflects an architecture dependency in that file’s CP15 instructions.

## Integration Points
This Makefile is the build-level integration hub for the SPEAr subset. It ties Kconfig choices to concrete combinations of family-common support, DT machine descriptors, and low-level SMP code.

## Risks
The main risk is mixing family-specific objects incorrectly, especially between ARMv5 and ARMv7 SPEAr variants. The explicit `-march=armv7-a` for hotplug is another sign that object selection must remain aligned with the architecture split.

## Test/Build Signals
Successful compilation under multiple family configurations is the key signal. Runtime validation is that the selected machines include the expected restart, timer, DMA, and SMP behavior.
