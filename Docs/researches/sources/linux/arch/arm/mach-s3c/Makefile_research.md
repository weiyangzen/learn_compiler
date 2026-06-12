# Research: sources/linux/arch/arm/mach-s3c/Makefile

## Purpose
Defines the base S3C machine object list and ties ATAGS, GPIO, and PM options to the relevant implementation files.

## Important APIs/Data Structures
- Always includes `init.o` and `cpu.o`.
- Includes `platformdata.o`, `devs.o`, and `dev-uart.o` only under `CONFIG_SAMSUNG_ATAGS`.
- Includes `gpio-samsung.o` under `CONFIG_GPIO_SAMSUNG`.
- Includes `pm.o`, `pm-common.o`, `pm-gpio.o`, and `wakeup-mask.o` under PM-related symbols.

## Control Flow
No runtime flow. The file expresses the legacy/static-device split in the build graph.

## Dependencies
Depends on the configuration symbols defined in the local Kconfig files.

## Integration Points
Acts as the top-level build contract for the S3C files in this subset and includes `Makefile.s3c64xx` for SoC-specific objects.

## Risks
Because `SAMSUNG_ATAGS` gates many files, it is easy to assume a source file is always built when it is actually excluded in DT-only configurations.

## Test/Build Signals
Check that the object list changes as expected with `SAMSUNG_ATAGS`, `GPIO_SAMSUNG`, and PM symbols.
