# Research: sources/linux/drivers/soc/atmel/Makefile

## Purpose
Maps Atmel/Microchip AT91 SoC Kconfig symbols to object files.

## Important APIs/data structures
Uses `obj-$(CONFIG_AT91_SOC_ID) += soc.o` and `obj-$(CONFIG_AT91_SOC_SFR) += sfr.o`.

## Control flow
kbuild includes `soc.o` and/or `sfr.o` according to enabled config symbols.

## Dependencies
Depends on the local Kconfig symbols and source files.

## Integration points
Provides the build connection for AT91 SoC bus identification and SFR nvmem support.

## Risks
Mechanical object-name mismatches would prevent configured drivers from building.

## Test/build signals
Builds with `CONFIG_AT91_SOC_ID=y` and `CONFIG_AT91_SOC_SFR=m/y` verify the mappings.
