# Research: sources/linux/drivers/thermal/samsung/Kconfig

## Purpose
Defines the Samsung Exynos TMU thermal driver configuration option.

## Important APIs/data structures
- `CONFIG_EXYNOS_THERMAL` is a tristate option named "Exynos thermal management unit driver".
- It depends on `THERMAL_OF` and `HAS_IOMEM`.

## Control flow
- When enabled, Kbuild uses the Samsung thermal Makefile to build the Exynos TMU object.
- The help text describes support for TMU initialization, temperature reporting, and cooling actions through thermal zones defined in device tree.

## Dependencies
- Thermal framework OF integration.
- MMIO support.
- Additional runtime dependencies are present in the driver source, including clocks, regulators, IRQs, and OF address/IRQ parsing.

## Integration points
- Feeds `sources/linux/drivers/thermal/samsung/Makefile`.
- Makes the Exynos platform driver available for Samsung Exynos TMU compatible nodes.

## Risks
- The Kconfig option does not enumerate all runtime subsystems used by the driver; those are expected from broader architecture/platform configuration.
- Disabling `THERMAL_OF` prevents this driver from being selected.

## Test/build signals
- `CONFIG_EXYNOS_THERMAL=y/m` should build `exynos_thermal.o` from `exynos_tmu.o`.
- Compile-test coverage should catch missing thermal OF or MMIO dependencies.
