# Research: sources/linux/drivers/thermal/samsung/Makefile

## Purpose
Builds the Samsung thermal driver object for the Exynos TMU implementation.

## Important APIs/data structures
- `obj-$(CONFIG_EXYNOS_THERMAL) += exynos_thermal.o`
- `exynos_thermal-y := exynos_tmu.o`

## Control flow
- Kbuild creates a composite `exynos_thermal.o` object when `CONFIG_EXYNOS_THERMAL` is enabled.
- The composite currently contains the single implementation file `exynos_tmu.o`.

## Dependencies
- Driven by `CONFIG_EXYNOS_THERMAL` from `samsung/Kconfig`.
- `exynos_tmu.o` depends on thermal framework, OF, clocks, regulators, and IRQ support from the driver source.

## Integration points
- Integrates Samsung Exynos TMU support into the thermal subsystem build.
- Leaves room for additional Samsung thermal objects to be added to `exynos_thermal-y`.

## Risks
- A source rename or additional file split requires updating `exynos_thermal-y`.
- If `CONFIG_EXYNOS_THERMAL=m`, the composite module must include all required implementation objects.

## Test/build signals
- Enabling the Kconfig option should produce `exynos_thermal.o` containing `exynos_tmu.o`.
- Link errors would indicate missing objects or external subsystem dependencies.
