# Research: sources/linux/drivers/misc/cardreader/Makefile

## Purpose
Maps cardreader Kconfig symbols to Kbuild objects, including the composite Realtek PCI cardreader module.

## Important APIs/Data Structures
Build mappings are `alcor_pci.o` for `CONFIG_MISC_ALCOR_PCI`, `rtsx_usb.o` for `CONFIG_MISC_RTSX_USB`, and `rtsx_pci.o` for `CONFIG_MISC_RTSX_PCI`. `rtsx_pci-objs` composes `rtsx_pcr.o` with chip-specific parameter files including the listed `rts5209.o`, `rts5229.o`, `rtl8411.o`, `rts5227.o`, `rts5249.o`, `rts5260.o`, `rts5228.o`, and additional variants.

## Control Flow
There is no runtime control flow. Kbuild links the selected source objects into either built-in code or modules. For Realtek PCI, chip-specific files are not independent modules; they are linked into the shared `rtsx_pci` object.

## Dependencies
Depends on `CONFIG_MISC_ALCOR_PCI`, `CONFIG_MISC_RTSX_PCI`, and `CONFIG_MISC_RTSX_USB` from Kconfig. The Realtek composite object depends on all listed variant source files and the shared `rtsx_pcr` core.

## Integration Points
The composite `rtsx_pci` module uses chip-specific `*_init_params` functions to populate the common `struct rtsx_pcr` operation table and per-chip register tables.

## Risks
Object list ordering is simple but important for inclusion. Removing a variant file can break support for a PCI ID handled by the common core. Adding a new Realtek PCI variant requires updating this object list as well as the shared core's dispatch.

## Test/Build Signals
Expected build outputs are `alcor_pci.o`, `rtsx_pci.o` with all variant objects linked, and `rtsx_usb.o` when their configs are enabled. Link success is the primary signal for the composite Realtek object.
