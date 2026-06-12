# Research: sources/linux/drivers/net/ethernet/atheros/atlx/Makefile

## Purpose

This Makefile is the Kbuild fragment for the `atlx` Atheros/Attansic Ethernet driver directory. It selects which object files are built based on kernel configuration symbols.

## Important APIs and Data Structures

The file uses Kbuild `obj-$(CONFIG_...)` assignment syntax. `CONFIG_ATL1` enables `atl1.o`, and `CONFIG_ATL2` enables `atl2.o`. There are no C APIs or data structures in this file.

## Control Flow

Build-time control flow is entirely declarative. When the kernel configuration sets `CONFIG_ATL1` to built-in or module, Kbuild adds `atl1.o` with matching linkage mode. When `CONFIG_ATL2` is set, Kbuild adds `atl2.o`. If neither symbol is enabled, this directory contributes no objects.

## Dependencies

The Makefile depends on the kernel Kbuild system and the configuration symbols `CONFIG_ATL1` and `CONFIG_ATL2`. It assumes corresponding source/object targets exist in the same directory.

## Integration Points

This file integrates the `atlx` directory with the parent kernel networking build. It is the build entry point that causes `atl1.c` to compile when the ATL1 driver is selected.

## Risks

The file is minimal, so the main risk is accidental omission or renaming of objects, which would make configured drivers disappear from the build. Because it directly maps config symbols to objects, any future split into multiple objects would need an updated Kbuild rule.

## Test and Build Signals

Build signals are straightforward: enabling `CONFIG_ATL1` should compile/link `atl1.o`, enabling `CONFIG_ATL2` should compile/link `atl2.o`, and disabling both should skip the directory outputs. Configuration coverage should include built-in and module modes if supported by the surrounding Kconfig.
