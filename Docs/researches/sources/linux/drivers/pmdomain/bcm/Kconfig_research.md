# Research: sources/linux/drivers/pmdomain/bcm/Kconfig

## Purpose
This Kconfig file exposes Broadcom PM-domain providers for BCM2835, Raspberry Pi firmware domains, Broadcom PMB, and BCM63xx controllers.

## Important APIs/Data Structures
It defines `BCM2835_POWER`, `RASPBERRYPI_POWER`, `BCM_PMB`, and `BCM63XX_POWER`. Each selects generic PM-domain support when PM is enabled; BCM2835 also selects reset-controller support, and Raspberry Pi firmware domains depend on built-in `RASPBERRYPI_FIRMWARE=y`.

## Control Flow
Architecture defaults enable BCM2835 and BCM PMB providers on their native platforms. Compile-test paths expose the drivers with OF. Users select the firmware or register-backed provider that matches their platform.

## Dependencies
Dependencies include Broadcom architecture symbols, OF for compile-test builds, Raspberry Pi firmware availability, BMIPS generic support, PM, and reset-controller support for BCM2835.

## Integration Points
The Broadcom Makefile maps these symbols to `bcm2835-power.o`, `raspberrypi-power.o`, `bcm-pmb.o`, and `bcm63xx-power.o`.

## Risks
BCM2835 and Raspberry Pi firmware providers can overlap conceptually; Kconfig help warns that domains used by firmware should be accessed through the firmware driver. Incorrect built-in/module dependency for firmware domains can break early consumers.

## Test/Build Signals
Kconfig/build tests should cover native Broadcom defconfigs, compile-test, PM disabled, firmware disabled, and all provider combinations.
