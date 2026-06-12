# Research: sources/linux/arch/powerpc/boot/cuboot-85xx.c

## Purpose
This file provides old-U-Boot compatibility for standard 85xx platforms without the CPM2-specific BRG fixup path.

## Important APIs / Data Structures
The main logic is `platform_fixups()`, which uses `bd_t bd` fields to patch memory size, four Ethernet MAC aliases, CPU clocks, SOC bus frequency, and serial clock-frequency properties.

## Control Flow
Boot enters `platform_init()`, which copies board data through `CUBOOT_INIT()`, initializes the embedded FDT and serial console, and registers the fixup callback. The fixup callback then performs memory, Ethernet, and clock repair and iterates serial children of the SOC node.

## Dependencies
It depends on `cuboot.h`, `ppcboot.h`, and wrapper FDT helpers. `TARGET_HAS_ETH3` adjusts the board-info view to expose the fourth Ethernet address field.

## Integration Points
The file participates in `cuImage` generation for 85xx boards and shares the same old-U-Boot adaptation model as the other cuboot wrappers.

## Risks
Hard-coded assumptions about Ethernet alias names and the `busfreq / 8` timebase relationship are board-family conventions, not universal truths. A firmware variant with different clocking data would yield an inaccurate FDT.

## Test / Build Signals
Build success for 85xx wrapper images and correct kernel-visible Ethernet MACs and bus/serial frequencies are the practical validation points.
