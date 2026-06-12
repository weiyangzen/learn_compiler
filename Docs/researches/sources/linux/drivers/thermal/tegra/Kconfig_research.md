# Research: sources/linux/drivers/thermal/tegra/Kconfig

## Purpose
This Kconfig fragment declares the NVIDIA Tegra thermal-driver menu and the three selectable drivers in this directory: SOCTHERM, BPMP thermal sensing, and Tegra30 TSENSOR.

## Important APIs and Data Structures
The important symbols are `TEGRA_SOCTHERM`, `TEGRA_BPMP_THERMAL`, and `TEGRA30_TSENSOR`. They are tristate symbols, so each driver can be built in, as a module, or omitted. The menu is gated by `ARCH_TEGRA || COMPILE_TEST`.

## Control Flow
Kconfig does not execute runtime logic. During configuration, selecting `TEGRA_SOCTHERM` enables the common SOCTHERM module and its SoC-specific objects via the Makefile. Selecting `TEGRA_BPMP_THERMAL` additionally requires `TEGRA_BPMP || COMPILE_TEST`. Selecting `TEGRA30_TSENSOR` requires `ARCH_TEGRA_3x_SOC || COMPILE_TEST`.

## Dependencies
The fragment depends on architecture symbols, compile-test availability, and the BPMP symbol for firmware-mediated thermal zones. The actual build expansion is handled by `drivers/thermal/tegra/Makefile`.

## Integration Points
The symbols are consumed by the directory Makefile and by `#ifdef CONFIG_ARCH_TEGRA_*_SOC` blocks in `soctherm.h` and `soctherm.c`. They also control whether platform-driver OF compatibles become build-visible.

## Risks
`TEGRA_SOCTHERM` has no direct dependency on individual `ARCH_TEGRA_*_SOC` symbols, so enabling it without a supported SoC object can build only the common pieces unless an architecture selection adds a data file. `COMPILE_TEST` allows broader build coverage but cannot validate the firmware, fuse, clock, reset, or devicetree runtime contracts.

## Test and Build Signals
Expected build signals are `CONFIG_TEGRA_SOCTHERM=m/y`, `CONFIG_TEGRA_BPMP_THERMAL=m/y`, or `CONFIG_TEGRA30_TSENSOR=m/y` producing the objects named in the Makefile. Configuration tests should verify dependencies hide BPMP thermal without `TEGRA_BPMP` except under `COMPILE_TEST`, and hide Tegra30 TSENSOR unless the Tegra30 SoC or compile-test path is enabled.
