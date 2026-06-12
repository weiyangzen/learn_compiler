# Research: sources/linux/drivers/net/wireless/microchip/Makefile

## Purpose
This Makefile descends into the WILC1000 driver directory when `CONFIG_WILC1000` is enabled.

## Important APIs/data structures
- `obj-$(CONFIG_WILC1000) += wilc1000/` is the only build rule.

## Control flow
Kbuild evaluates `CONFIG_WILC1000`; when it is set to built-in or module, the `wilc1000/` subdirectory Makefile participates in the build.

## Dependencies
It depends on Kbuild and the `CONFIG_WILC1000` symbol defined by the nested WILC1000 Kconfig.

## Integration points
This is the build-system bridge from the Microchip vendor directory to the WILC1000 core, SDIO, and SPI object rules.

## Risks
If `CONFIG_WILC1000_SDIO` or `CONFIG_WILC1000_SPI` select `WILC1000` but this rule is removed, no WILC objects will be built. The rule intentionally keys on the common core symbol rather than bus-specific symbols.

## Test/build signals
With either WILC1000 bus option enabled, Kbuild should enter `drivers/net/wireless/microchip/wilc1000/` and produce the core object plus selected bus object.
