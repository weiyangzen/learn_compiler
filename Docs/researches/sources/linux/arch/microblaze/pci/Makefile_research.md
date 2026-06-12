# Research: sources/linux/arch/microblaze/pci/Makefile

## Purpose
Builds the MicroBlaze PCI iomap support when PCI is enabled.

## Important APIs/Data Structures
Adds `iomap.o` to `obj-y` under `CONFIG_PCI`.

## Control Flow
Kbuild conditionally links the PCI iomap implementation only when PCI support is configured.

## Dependencies
Depends on the `CONFIG_PCI` symbol.

## Integration Points
Feeds the architecture PCI support used by `xilinx_pci_init()` and generic PCI I/O mapping paths.

## Risks
If PCI is enabled without this object, generic PCI I/O virtual-address handling would be incomplete.

## Test/Build Signals
Build signal is the conditional object inclusion on `CONFIG_PCI`.
