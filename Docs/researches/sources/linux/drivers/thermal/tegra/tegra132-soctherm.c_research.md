# Research: sources/linux/drivers/thermal/tegra/tegra132-soctherm.c

## Purpose
This file supplies Tegra132-specific SOCTHERM descriptor data for the common driver, including the Denver/CCROC throttle path selection.

## Important APIs and Data Structures
The exported object is `tegra132_soctherm`. It defines the shared TSENSOR configuration, four `tegra_tsensor_group` descriptors using Tegra124 binding IDs, eight TSENSOR descriptors with Tegra132 correction coefficients, and a Tegra124-style fuse descriptor with spare realignment. The SoC descriptor sets `use_ccroc = true`.

## Control Flow
There is no executable driver logic in this file. `soctherm.c` consumes `tegra132_soctherm` for `nvidia,tegra132-soctherm`; this changes common-driver behavior by requiring a `ccroc-reg` resource and using CCROC CPU throttle programming instead of CAR programming.

## Dependencies
The file depends on `soctherm.h`, Tegra124 thermal binding IDs, and the common fuse/calibration code. It is built when `CONFIG_ARCH_TEGRA_132_SOC` is selected.

## Integration Points
The descriptor feeds the common thermal-zone, calibration, thermtrip, and throttle setup paths. `use_ccroc` integrates with `throttlectl_cpu_level_cfg()`, `throttlectl_cpu_level_select()`, and CCROC register programming in the common driver.

## Risks
Because Tegra132 reuses Tegra124 binding IDs but has a different CPU throttle control block, incorrect `use_ccroc` handling can break thermal throttling even if temperature readings work. Sensor table entries are not declared `const`, unlike nearby SoC files, so accidental writes would be possible inside the composite module.

## Test and Build Signals
Build signals are successful linking with `CONFIG_ARCH_TEGRA_132_SOC`. Runtime signals include probe requiring `ccroc-reg`, successful fuse calibration via spare realignment, CCROC global throttle enablement, and normal CPU/GPU/MEM/PLL thermal-zone updates.
