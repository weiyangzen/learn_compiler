# Research: sources/linux/drivers/soc/amlogic/Kconfig

## Purpose
Defines Amlogic Meson SoC driver configuration options for canvas, clock measurement, and SoC identification support.

## Important APIs/data structures
Configuration symbols are `MESON_CANVAS`, `MESON_CLK_MEASURE`, `MESON_GX_SOCINFO`, and `MESON_MX_SOCINFO`. The clock-measure option selects `REGMAP_MMIO`; the SoC info options select `SOC_BUS`.

## Control flow
Kconfig exposes the Amlogic menu and applies dependencies such as `ARCH_MESON || COMPILE_TEST`, ARM/ARM64 family restrictions, defaults, and selected helper subsystems.

## Dependencies
Depends on Amlogic architecture symbols or compile-test support. SoC info drivers depend on the kernel SoC bus; clock measure depends on MMIO regmap.

## Integration points
The symbols map directly to object selection in `drivers/soc/amlogic/Makefile`. They also control whether Amlogic APIs such as canvas allocation are available to other drivers.

## Risks
Incorrect dependencies can expose drivers on unsupported architectures or hide drivers from valid Meson builds. `MESON_CLK_MEASURE` defaults to `ARCH_MESON`, so build regressions can affect normal Meson defconfigs.

## Test/build signals
Kconfig visibility and Meson defconfig builds are the main signals. `COMPILE_TEST` builds validate portability of the C files.
