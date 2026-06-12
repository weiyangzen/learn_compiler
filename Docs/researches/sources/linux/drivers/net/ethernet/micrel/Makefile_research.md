# Research: sources/linux/drivers/net/ethernet/micrel/Makefile

## Purpose

This Makefile maps Micrel Ethernet Kconfig symbols to the object files that implement each selected driver. It is the build-system companion to `drivers/net/ethernet/micrel/Kconfig`.

## Important APIs/Data Structures

- `obj-$(CONFIG_KS8842) += ks8842.o` builds the generic bus KS8842 driver.
- `obj-$(CONFIG_KS8851) += ks8851_common.o ks8851_spi.o` builds the SPI KS8851 driver from common and SPI-specific objects.
- `obj-$(CONFIG_KS8851_MLL) += ks8851_common.o ks8851_par.o` builds the memory-mapped/multiplexed KS8851 variant.
- `obj-$(CONFIG_KSZ884X_PCI) += ksz884x.o` builds the PCI KSZ884X driver.

## Control Flow

Kbuild expands each `obj-$(CONFIG_...)` assignment according to whether the symbol is `y`, `m`, or unset. Shared KS8851 code is included for both SPI and MLL variants, while variant-specific transport objects are built only for their selected configuration.

## Dependencies

The file depends on Kconfig symbols defined in the Micrel Kconfig file. It also depends on the corresponding source files existing in the Micrel driver directory and on Kbuild's standard `obj-y`/`obj-m` behavior.

## Integration Points

- The parent Ethernet Makefile includes this directory when Micrel drivers are part of the configured build.
- Kconfig help text says the KSZ884X PCI module is named `ksz884x`, matching the object listed here.
- KS8851 variants share `ks8851_common.o`, so both configurations integrate through common driver code plus bus-specific glue.

## Risks

- If both KS8851 variants are enabled as modules, shared object handling must produce valid module composition according to the surrounding Kbuild rules.
- Object names must stay synchronized with source filenames and Kconfig symbol names.
- Adding a new Micrel driver requires updates in both Kconfig and this Makefile; changing only one causes invisible or unbuildable code.

## Test/Build Signals

- Build matrix should include each symbol as built-in and module where dependencies allow.
- Enabling both KS8851 SPI and MLL should verify that shared common code links cleanly.
- `make M=drivers/net/ethernet/micrel` should build only objects selected by the active configuration.
