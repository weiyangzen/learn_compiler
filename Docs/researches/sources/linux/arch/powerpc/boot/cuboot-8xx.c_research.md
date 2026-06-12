# Research: sources/linux/arch/powerpc/boot/cuboot-8xx.c

## Purpose
This wrapper adapts old-U-Boot board info for 8xx systems and patches CPM-related clock properties in addition to memory, MAC, and CPU clocks.

## Important APIs / Data Structures
`bd_t bd` contains the firmware handoff. `platform_fixups()` updates memory, two Ethernet MACs, CPU clocks, and the clock-frequency properties of `/soc/cpm` and `/soc/cpm/brg`.

## Control Flow
`platform_init()` runs the common cuboot bootstrap and registers `platform_fixups()`. Later, the fixup callback stamps memory and clocks into the tree, then looks up explicit CPM node paths and patches their clocks.

## Dependencies
It depends on the generic cuboot layer plus 8xx/CPM-specific board-info fields from `ppcboot.h`.

## Integration Points
The wrapper Makefile selects it under `CONFIG_PPC_8xx`, and its CPM clock properties complement early console or kernel CPM drivers that consult the final device tree.

## Risks
The code assumes the DTS uses exact `/soc/cpm` and `/soc/cpm/brg` paths. If the tree structure changes, the fixups quietly stop applying.

## Test / Build Signals
Build signals are successful generation of 8xx wrapper images. Runtime signals are correct CPM clocking and Ethernet/MEM frequency data in the booted kernel.
