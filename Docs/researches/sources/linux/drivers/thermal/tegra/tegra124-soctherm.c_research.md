# Research: sources/linux/drivers/thermal/tegra/tegra124-soctherm.c

## Purpose
This file supplies Tegra124 SOCTHERM static hardware description data for the common Tegra SOCTHERM driver.

## Important APIs and Data Structures
The exported object is `tegra124_soctherm`. The file defines one shared `tegra124_tsensor_config`, four thermal sensor groups, eight calibrated TSENSOR entries, and a `tegra124_soctherm_fuse` layout. Tegra124 uses 1000 mC threshold grain, 8 threshold bits, CAR-based CPU throttling (`use_ccroc = false`), and spare fuse realignment at offset `0x1fc`.

## Control Flow
The common SOCTHERM probe selects this descriptor for `nvidia,tegra124-soctherm`. The descriptor drives calibration fuse reads, sensor enablement, PDIV/hotspot programming, thermal-zone registration, interrupt bit selection, and thermtrip threshold programming.

## Dependencies
The file depends on `soctherm.h`, Tegra124 thermal DT binding IDs, and the Tegra fuse layout documented in `soctherm-fuse.c`. It is compiled into the SOCTHERM composite object under `CONFIG_ARCH_TEGRA_124_SOC`.

## Integration Points
The sensor IDs match Tegra124 DT thermal-zone bindings. Group fields map the common CPU/GPU/PLL/MEM zones to SOCTHERM readback registers and THERMCTL groups. Per-sensor `fuse_corr_alpha` and `fuse_corr_beta` values feed the common calibration math.

## Risks
Tegra124 and Tegra132 share binding IDs but differ in throttle register path; carrying data between them incorrectly can misprogram CPU throttling. The fuse descriptor relies on the spare realignment register for missing SHIFT_CP bits, so regressions in fuse handling will particularly affect this SoC.

## Test and Build Signals
Build coverage requires `CONFIG_ARCH_TEGRA_124_SOC` with `CONFIG_TEGRA_SOCTHERM`. Runtime signals are four thermal zones, eight sensor calibration writes, CAR register throttle enablement, 1 C threshold granularity, and plausible CPU/GPU/MEM/PLL temperatures.
