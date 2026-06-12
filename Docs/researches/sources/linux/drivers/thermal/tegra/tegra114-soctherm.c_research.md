# Research: sources/linux/drivers/thermal/tegra/tegra114-soctherm.c

## Purpose
This file provides the Tegra114-specific data tables consumed by the common SOCTHERM driver: TSENSOR configuration, sensor groups, per-sensor fuse correction data, thermtrip masks, threshold granularity, and fuse layout.

## Important APIs and Data Structures
The exported object is `tegra114_soctherm`. Static data includes `tegra114_tsensor_config`, four `tegra_tsensor_group` entries for CPU/GPU/PLL/MEM, eight `tegra_tsensor` entries, and `tegra114_soctherm_fuse`. Tegra114 uses 1000 mC threshold grain and 8 threshold bits.

## Control Flow
This file contains data, not executable probe logic. At runtime, `soctherm.c` selects `tegra114_soctherm` for `nvidia,tegra114-soctherm`, iterates its sensors for calibration and enablement, iterates its groups for thermal-zone registration and trip programming, and uses its fuse descriptor in `soctherm-fuse.c`.

## Dependencies
The file depends on `soctherm.h` for structure definitions and common register masks, and on `dt-bindings/thermal/tegra114-soctherm.h` for sensor IDs. It is linked into the composite driver when `CONFIG_ARCH_TEGRA_114_SOC` is enabled.

## Integration Points
The descriptor integrates with the common driver OF match table and with thermal-zone DT sensor indices. CPU, GPU, MEM, and PLL groups map to `SENSOR_TEMP1`/`SENSOR_TEMP2` fields and to THERMCTL group offsets. The fuse common register is `FUSE_VSENSOR_CALIB`.

## Risks
The table encodes hardware constants directly; bad correction coefficients, fuse offsets, threshold masks, or hotspot offsets produce incorrect temperatures or unsafe thermtrip programming. Tegra114 has no `thermtrips` table in the descriptor, so the common driver falls back to critical trips or maximum shutdown temperature.

## Test and Build Signals
Build succeeds when the Tegra114 architecture symbol links this file into `tegra-soctherm`. Runtime validation should show eight raw sensors enabled, four thermal zones registered, 1 C hardware threshold granularity, valid fuse calibration, and thermtrip programming for CPU/GPU/MEM/PLL groups.
