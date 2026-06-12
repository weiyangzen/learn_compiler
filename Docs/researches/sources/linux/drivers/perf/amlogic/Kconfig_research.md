# Research: sources/linux/drivers/perf/amlogic/Kconfig

## Purpose
This Kconfig file defines the Amlogic DDR bandwidth PMU option. It allows Amlogic SoC DDR bandwidth monitoring support to be built when the platform or compile-test environment is suitable.

## Important APIs/Data Structures
- `CONFIG_MESON_DDR_PMU` is a tristate option labeled "Amlogic DDR Bandwidth Performance Monitor".
- It depends on `ARCH_MESON || COMPILE_TEST`.
- The help text describes multi-channel DDR bandwidth monitoring through perf.

## Control Flow
There is no runtime control flow. Selecting `MESON_DDR_PMU` causes the parent perf Makefile to enter the Amlogic subdirectory and build the composite G12 DDR PMU object.

## Dependencies
The option depends on the Meson architecture or compile-test. Runtime operation also requires device tree nodes compatible with the hardware backend in `meson_g12_ddr_pmu.c`, though those details are outside this Kconfig file.

## Integration Points
The parent `drivers/perf/Kconfig` sources this file, and the parent `drivers/perf/Makefile` uses `CONFIG_MESON_DDR_PMU` to include `drivers/perf/amlogic/`.

## Risks
The dependency is intentionally broad for Amlogic platforms, so unsupported Meson variants must be filtered by device tree compatible matching in the driver. If additional Amlogic DDR PMU generations are added, the single symbol may need either more backend objects or finer-grained symbols.

## Test/Build Signals
Build signals include `CONFIG_MESON_DDR_PMU=m` or `y` compiling the Amlogic Makefile composite object. Kconfig visibility should be checked on `ARCH_MESON` and under `COMPILE_TEST`.
