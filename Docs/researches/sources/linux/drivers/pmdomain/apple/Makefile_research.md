# Research: sources/linux/drivers/pmdomain/apple/Makefile

## Purpose
This Makefile builds the Apple PMGR power-state driver when configured.

## Important APIs/Data Structures
`obj-$(CONFIG_APPLE_PMGR_PWRSTATE) += pmgr-pwrstate.o` is the only object mapping.

## Control Flow
Kbuild includes `pmgr-pwrstate.o` as a built-in object when the bool Kconfig symbol is enabled.

## Dependencies
Kconfig supplies the required PM-domain, regmap/syscon, and reset-controller dependencies.

## Integration Points
It is reached through the top-level PM-domain Makefile's `apple/` descent.

## Risks
An object-name mismatch would silently prevent the configured driver from building.

## Test/Build Signals
Build with `CONFIG_APPLE_PMGR_PWRSTATE=y` and disabled to verify object inclusion and exclusion.
