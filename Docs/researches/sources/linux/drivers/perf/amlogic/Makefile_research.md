# Research: sources/linux/drivers/perf/amlogic/Makefile

## Purpose
This Makefile builds the Amlogic Meson DDR PMU driver as a composite object when `CONFIG_MESON_DDR_PMU` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_MESON_DDR_PMU) += meson_ddr_pmu_g12.o` selects the composite module or built-in object.
- `meson_ddr_pmu_g12-y := meson_ddr_pmu_core.o meson_g12_ddr_pmu.o` combines the shared core with the G12/SM1 hardware backend.

## Control Flow
There is no runtime control flow. Kbuild first compiles the core and backend source files, then links them into `meson_ddr_pmu_g12.o`.

## Dependencies
The Makefile depends on the `MESON_DDR_PMU` Kconfig symbol and on both source files exporting/declaring the shared `meson_ddr_pmu_create()` and `meson_ddr_pmu_remove()` interfaces through the Amlogic DDR PMU header.

## Integration Points
The parent perf Makefile includes this directory when `CONFIG_MESON_DDR_PMU` is set. The composite object contains both platform driver registration from `meson_g12_ddr_pmu.c` and perf core implementation from `meson_ddr_pmu_core.c`.

## Risks
Adding another hardware generation to the same Kconfig symbol requires updating this composite object or adding a new object target. If either component file is omitted, probe or shared core symbols will fail at link time.

## Test/Build Signals
Build tests with `CONFIG_MESON_DDR_PMU=y` and `m` should produce `meson_ddr_pmu_g12.o` and include both component objects. Linker errors are the primary signal for broken core/backend coupling.
