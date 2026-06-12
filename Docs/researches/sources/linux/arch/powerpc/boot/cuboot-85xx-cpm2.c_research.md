# Research: sources/linux/arch/powerpc/boot/cuboot-85xx-cpm2.c

## Purpose
This wrapper handles old-U-Boot compatibility for 85xx boards that also expose CPM2 functionality. It extends the generic 85xx fixup pattern with CPM2 BRG clock repair.

## Important APIs / Data Structures
`bd_t bd` supplies memory, Ethernet, core/bus clocks, and `bi_brgfreq`. `platform_fixups()` updates memory, MAC aliases for three Ethernet devices, CPU clocks, SOC bus-frequency, serial node clocks, and the clock-frequency property of the `fsl,cpm2-brg` node.

## Control Flow
`platform_init()` performs standard cuboot startup, FDT init, serial-console init, and fixup registration. The later fixup walk first patches general properties, then finds a CPM2 BRG compatible node and stamps it with `bd.bi_brgfreq`.

## Dependencies
It depends on the generic cuboot bootstrap, `TARGET_CPM2` board-info definitions from `ppcboot.h`, and device-tree search helpers.

## Integration Points
The boot Makefile selects this file for `CONFIG_FSL_SOC_BOOKE`. It complements `cpm-serial.c`, because correct BRG frequency in the FDT matters to CPM-based serial consumers after the kernel starts.

## Risks
The wrapper assumes a particular alias layout for three Ethernet controllers and a single CPM2 BRG compatible node. Boards deviating from that model may boot with stale or partial clock data.

## Test / Build Signals
Build signal is inclusion in 85xx wrapper images. Runtime signals include correct serial and CPM timing in the kernel after booting through the wrapped image.
