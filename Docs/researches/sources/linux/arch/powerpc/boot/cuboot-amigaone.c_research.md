# Research: sources/linux/arch/powerpc/boot/cuboot-amigaone.c

## Purpose
This is a minimal old-U-Boot compatibility wrapper for AmigaOne systems. It mainly converts firmware board data into generic memory and CPU clock device-tree properties.

## Important APIs / Data Structures
`bd_t bd` holds the copied board descriptor. `platform_fixups()` calls `dt_fixup_memory()` and `dt_fixup_cpu_clocks()` and does not touch Ethernet or SOC-specific child clocks.

## Control Flow
`platform_init()` performs standard cuboot startup, initializes the embedded FDT and serial console, and assigns `platform_fixups()`. The later callback patches only the broad memory and clock values.

## Dependencies
It depends on `cuboot.h`, `ppcboot.h`, and the wrapper runtime.

## Integration Points
It is selected by the boot Makefile under `CONFIG_AMIGAONE` and is one of the simplest examples of the generic cuboot adaptation pattern.

## Risks
Because it performs fewer fixups than most wrappers, it assumes the bundled DTS and firmware already describe buses, serial ports, and MACs correctly. If not, the wrapper will not repair them.

## Test / Build Signals
Build signal is generation of `cuImage.amigaone`. Runtime validation is successful boot with correct RAM sizing and CPU/bus clock properties.
