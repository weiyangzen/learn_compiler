# Research: sources/linux/drivers/net/wireless/st/Makefile

## Purpose
This Makefile connects the ST wireless vendor directory to the CW1200 subdirectory build.

## Important APIs/data structures
The only build rule is `obj-$(CONFIG_CW1200) += cw1200/`. It makes the `cw1200` subdirectory participate in the kernel build when the CW1200 core symbol is enabled as built-in or module.

## Control flow
Kbuild expands `obj-y` or `obj-m` depending on `CONFIG_CW1200`. When the symbol is unset, no object or subdirectory from this vendor tree is entered by this Makefile.

## Dependencies
The rule depends on the `CONFIG_CW1200` symbol from `st/cw1200/Kconfig` and on the presence of the `cw1200/Makefile` underneath this directory.

## Integration points
This file is the bridge between the vendor-level wireless build tree and the CW1200-specific build rules. The CW1200 sub-Makefile then creates the core, SDIO, and SPI objects.

## Risks
Because the subdirectory is gated by the core symbol, bus-only configuration without `CONFIG_CW1200` cannot build. That matches the Kconfig dependencies but is worth preserving if symbols are refactored.

## Test/build signals
Configuration with `CONFIG_CW1200=y` should descend into `drivers/net/wireless/st/cw1200/`. With `CONFIG_CW1200=m`, the subdirectory should produce module objects. With the symbol unset, no CW1200 build output should be generated.
