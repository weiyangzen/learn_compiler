# Research: sources/linux/arch/mips/cobalt/Makefile

## Purpose
- Declares which Cobalt platform source files are built into the MIPS architecture subtree and gates PCI support on `CONFIG_PCI`.

## Important APIs and Data Structures
- Uses Kbuild variables `obj-y` and `obj-$(CONFIG_PCI)` to compose the platform object list.

## Control Flow
- Always builds buttons, IRQ, LCD, LED, MTD, reset, RTC, serial, setup, and time support.
- Adds `pci.o` only when PCI is enabled in configuration.

## Dependencies
- Depends on Kbuild and the presence of the listed source files.

## Integration Points
- Defines the compilation boundary for the Cobalt board-support package.

## Risks
- Missing or misordered objects here would drop platform initialization code from the final kernel image.

## Test/Build Signals
- Build-time signal is whether the expected platform objects are linked for Cobalt kernels, with `pci.o` present only under `CONFIG_PCI`.
