# Research: sources/linux/drivers/pinctrl/samsung/Kconfig

## Purpose
This Kconfig file defines the Samsung pinctrl configuration symbols for the common Samsung pinctrl core, Exynos variants, and S3C64XX support. It controls when the Samsung pinctrl objects are visible and what common subsystems are selected.

## Important APIs/data structures
The file defines `PINCTRL_SAMSUNG`, `PINCTRL_EXYNOS`, `PINCTRL_EXYNOS_ARM`, `PINCTRL_EXYNOS_ARM64`, and `PINCTRL_S3C64XX`. `PINCTRL_SAMSUNG` is an internal common symbol that selects `GPIOLIB`, `PINMUX`, and `PINCONF`. Exynos and S3C64XX symbols select that common symbol. Architecture and compile-test conditions constrain when user-visible options are available.

## Control flow
Kconfig evaluation first exposes user-selectable SoC-family options based on architecture or `COMPILE_TEST && OF`. Enabling `PINCTRL_EXYNOS` selects the common Samsung core and conditionally selects ARMv7 or ARMv8 companion symbols for matching architectures. Enabling `PINCTRL_S3C64XX` selects the same common Samsung core. The ARM-specific Exynos options depend on `PINCTRL_EXYNOS` and are only prompt-visible for compile-test builds.

## Dependencies
`PINCTRL_EXYNOS` depends on `ARCH_EXYNOS`, `ARCH_S5PV210`, or compile testing with OF. It selects `PINCTRL_EXYNOS_ARM` when building ARM Exynos/S5PV210 and `PINCTRL_EXYNOS_ARM64` when building ARM64 Exynos. `PINCTRL_S3C64XX` depends on `ARCH_S3C64XX` or compile testing with OF. The common symbol depends implicitly on the pinctrl subsystem including this Kconfig file.

## Integration points
The symbols defined here drive object selection in `sources/linux/drivers/pinctrl/samsung/Makefile`. They also ensure the pinctrl core, pinmux, pinconf, and gpiolib infrastructure are present before Samsung driver objects are built. Architecture symbols integrate these drivers with Samsung platform builds and compile-test coverage.

## Risks
Incorrect dependencies can expose Samsung drivers without OF or architecture support, causing build failures or unusable platform drivers. Conditional `select` statements for ARM and ARM64 must stay aligned with the Makefile object names and source-level expectations. Because `PINCTRL_SAMSUNG` is a silent common symbol, user-visible family symbols must consistently select it.

## Test/build signals
Configuration tests should show `PINCTRL_EXYNOS` available on Exynos/S5PV210 or `COMPILE_TEST && OF`, and `PINCTRL_S3C64XX` available on S3C64XX or `COMPILE_TEST && OF`. Enabling Exynos should select the Samsung common symbol and the matching ARM-specific helper symbol for native ARM or ARM64 Exynos builds.
