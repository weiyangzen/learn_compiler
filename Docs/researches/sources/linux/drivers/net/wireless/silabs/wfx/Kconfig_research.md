# Research: sources/linux/drivers/net/wireless/silabs/wfx/Kconfig

## Purpose
This Kconfig file defines the Silicon Labs WF200/WFX wireless driver option and its compile-time dependencies.

## Important APIs/Data Structures
`config WFX` is a tristate driver option. It depends on `MAC80211`, on `(SPI || MMC)`, and has a special `MMC || !MMC` dependency to avoid a built-in WFX driver with MMC only available as a module.

## Control Flow
Kconfig exposes the WFX prompt when dependencies are met. The resulting `CONFIG_WFX` value controls parent and WFX Makefile object inclusion.

## Dependencies
The driver requires mac80211 and at least one transport, SPI or MMC/SDIO. Device Tree declaration is noted for SDIO because Silabs lacks reliable SDIO vendor IDs.

## Integration Points
The option enables the shared WFX core and conditionally compiled bus backends in `wfx/Makefile`.

## Risks
Dependency changes can create invalid link combinations, especially around built-in/module mismatches with MMC. The help text warns that SDIO probing depends on Device Tree, so configuration alone does not guarantee device binding.

## Test/Build Signals
Signals include Kconfig dependency checks, all four combinations of SPI/MMC availability where practical, and module/built-in builds without unresolved transport symbols.
