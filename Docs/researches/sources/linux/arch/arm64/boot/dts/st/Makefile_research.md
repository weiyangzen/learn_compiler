# Research: sources/linux/arch/arm64/boot/dts/st/Makefile

## Purpose
This Makefile declares the STM32 arm64 DTBs that should be built for ST platforms.

## Important APIs/data structures
It is a single `dtb-$(CONFIG_ARCH_STM32) += ...` multiline manifest listing DK and EV1 variants for STM32MP21/23/25 boards.

## Control flow
Kbuild conditionally includes the listed DTBs under `CONFIG_ARCH_STM32` and builds them with `dtc`.

## Dependencies
It depends on the ST architecture config symbol and the corresponding source DTS files.

## Integration points
It integrates the ST DTS subtree into the shared arm64 `dtbs` target.

## Risks
The file is small, so the usual risk is simple drift rather than logic errors: renamed boards or new kits not reflected in the manifest.

## Test/build signals
Successful output of the four listed `stm32mp*` DTBs is the relevant build signal.
