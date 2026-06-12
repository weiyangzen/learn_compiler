# Research: sources/linux/drivers/net/ethernet/amazon/Makefile

## Purpose

This Makefile connects the Amazon Ethernet vendor directory to the ENA subdirectory when the ENA Kconfig symbol is enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_ENA_ETHERNET) += ena/` tells Kbuild to descend into the `ena` directory when ENA is built in or as a module.

## Control Flow

Kbuild expands the `obj-*` assignment according to `CONFIG_ENA_ETHERNET`. If the symbol is unset, the ENA subdirectory is not built. If it is `y` or `m`, Kbuild processes the nested ENA Makefile accordingly.

## Dependencies

The Makefile depends on the `CONFIG_ENA_ETHERNET` symbol from the local `Kconfig` file. It has no direct C source dependencies.

## Integration Points

This file is the parent build glue for `sources/linux/drivers/net/ethernet/amazon/ena/Makefile`, which defines the actual ENA object composition.

## Risks

The file is minimal; the main risk is symbol mismatch. If Kconfig renames `ENA_ETHERNET` without updating this Makefile, the driver would silently stop building.

## Test/Build Signals

A configured kernel with `CONFIG_ENA_ETHERNET=m` should descend into `amazon/ena/` and produce an ENA module. With the symbol unset, no ENA objects should be compiled from this vendor directory.
