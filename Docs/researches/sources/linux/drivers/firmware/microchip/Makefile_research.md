# Research: sources/linux/drivers/firmware/microchip/Makefile

## Purpose
Builds the Microchip PolarFire SoC auto-update driver.

## Important APIs/data structures
The rule is `obj-$(CONFIG_POLARFIRE_SOC_AUTO_UPDATE) += mpfs-auto-update.o`.

## Control flow
Kbuild includes `mpfs-auto-update.o` when the config symbol is enabled.

## Dependencies
Depends on Kconfig selecting the system-controller and firmware-upload prerequisites.

## Integration points
Connects `mpfs-auto-update.c` to the firmware driver build.

## Risks
No local ordering constraints are expressed; dependencies must be correct in Kconfig.

## Test/build signals
Expected output is built-in code or `mpfs-auto-update.ko`.
