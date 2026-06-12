# Research: sources/linux/drivers/pmdomain/bcm/Makefile

## Purpose
This Makefile maps Broadcom PM-domain Kconfig symbols to their provider objects.

## Important APIs/Data Structures
It builds `bcm-pmb.o`, `bcm2835-power.o`, `bcm63xx-power.o`, and `raspberrypi-power.o` according to `CONFIG_BCM_PMB`, `CONFIG_BCM2835_POWER`, `CONFIG_BCM63XX_POWER`, and `CONFIG_RASPBERRYPI_POWER`.

## Control Flow
Kbuild includes each object when its bool symbol is enabled.

## Dependencies
Kconfig enforces the architecture, OF, PM, firmware, and reset-controller dependencies needed by the C files.

## Integration Points
It is reached through the top-level PM-domain Makefile's `bcm/` descent.

## Risks
Object-symbol mismatches or omissions would leave selected Broadcom platforms without their power-domain provider.

## Test/Build Signals
Build each symbol enabled and disabled, including Broadcom all-y style configurations with multiple providers selected.
