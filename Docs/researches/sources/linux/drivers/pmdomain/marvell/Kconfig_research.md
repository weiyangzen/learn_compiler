# Research: sources/linux/drivers/pmdomain/marvell/Kconfig

## Purpose
This Kconfig fragment declares Marvell PM-domain support for the PXA1908 power controller.

## Important APIs/Data Structures
The only symbol is `PXA1908_PM_DOMAINS`, a tristate option titled "Marvell PXA1908 power domains". It depends on OF and PM, defaults to `y` for `ARCH_MMP && ARM64`, and selects `AUXILIARY_BUS`, `MFD_SYSCON`, `PM_GENERIC_DOMAINS`, and `PM_GENERIC_DOMAINS_OF`.

## Control Flow
The menu is visible when `ARCH_MMP` or `COMPILE_TEST` is enabled. Enabling `PXA1908_PM_DOMAINS` causes the Marvell Makefile to build the PXA1908 power-controller object as built-in or module according to the tristate value.

## Dependencies
Dependencies are architecture/build-test visibility, device tree, PM core, auxiliary bus support, syscon MFD access, and generic PM-domain OF support.

## Integration Points
This symbol drives compilation of `pxa1908-power-controller.o` in the adjacent Makefile. The selected generic PM-domain and OF support are required for provider registration and consumer attachment in that driver.

## Risks
The help text contains a typo, "power domanis", which is cosmetic but visible in configuration UI. Because the symbol is tristate while selected generic PM-domain symbols may be built-in depending on configuration, module/built-in combinations should be checked. `COMPILE_TEST` visibility can expose missing architecture assumptions in the driver.

## Test/Build Signals
Build as built-in and module under `ARCH_MMP && ARM64`, and under `COMPILE_TEST` with OF and PM enabled. Confirm that selecting the symbol also enables auxiliary bus, syscon, and generic PM-domain OF dependencies.
