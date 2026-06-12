# Research: sources/linux/drivers/memory/samsung/Kconfig

## Purpose
This Kconfig fragment defines the Samsung Exynos memory-controller configuration menu. It gates the Exynos DMC DVFS driver and the Exynos SROM controller driver behind a common `SAMSUNG_MC` boolean.

## Important APIs and Data Structures
The important symbols are `SAMSUNG_MC`, `EXYNOS5422_DMC`, and `EXYNOS_SROM`. `SAMSUNG_MC` is a grouping symbol for Samsung Exynos memory-controller support. `EXYNOS5422_DMC` is a tristate selecting the dynamic memory controller driver. `EXYNOS_SROM` is a boolean selecting the static memory controller support.

## Control Flow
Kconfig evaluation first exposes `SAMSUNG_MC`, defaulting to a visible prompt only for compile testing. When enabled, it exposes `EXYNOS5422_DMC` and `EXYNOS_SROM`. The selected symbols then control object inclusion in the adjacent Makefile.

## Dependencies
`EXYNOS5422_DMC` depends on Exynos architecture support or compile-test I/O support, `DEVFREQ_GOV_SIMPLE_ONDEMAND`, and both `PM_DEVFREQ` and `PM_DEVFREQ_EVENT`; it also selects `DDR`. `EXYNOS_SROM` depends on ARM Exynos or compile-test I/O support.

## Integration Points
The symbols map directly to `obj-$(CONFIG_EXYNOS5422_DMC)` and `obj-$(CONFIG_EXYNOS_SROM)` in `sources/linux/drivers/memory/samsung/Makefile`. They also express runtime subsystem integration: DMC needs devfreq, devfreq-event, OPP/regulator/clock infrastructure, while SROM needs platform/OF MMIO support.

## Risks
The parent `SAMSUNG_MC` symbol can hide both driver options if not enabled by architecture defaults or compile-test selection. `EXYNOS5422_DMC` has several dependency gates, so missing devfreq-event or governor support will silently remove the driver from builds. `EXYNOS_SROM` is boolean, not module-capable in this fragment.

## Test and Build Signals
Build signals are visible in generated configs: enabling `CONFIG_EXYNOS5422_DMC` should compile `exynos5422-dmc.o`, and enabling `CONFIG_EXYNOS_SROM` should compile `exynos-srom.o`. Compile-test coverage should verify dependency expressions under non-Exynos builds with `HAS_IOMEM`.
