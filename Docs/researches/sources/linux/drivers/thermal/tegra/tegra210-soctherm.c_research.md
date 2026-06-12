# Research: sources/linux/drivers/thermal/tegra/tegra210-soctherm.c

## Purpose
This file provides Tegra210 SOCTHERM descriptor data, including wider threshold masks and a descriptor-owned thermtrip table for optional DT-provided shutdown temperatures.

## Important APIs and Data Structures
The exported object is `tegra210_soctherm`. Static tables include `tegra210_tsensor_config`, four sensor groups, eight TSENSOR entries, `tegra210_soctherm_fuse`, and `tegra210_tsensor_thermtrips`. Tegra210 uses 500 mC threshold grain and 9 threshold bits.

## Control Flow
The common SOCTHERM driver selects this descriptor for `nvidia,tegra210-soctherm`. During probe, the common code can populate `tegra210_tsensor_thermtrips` from the `nvidia,thermtrips` DT property, calculate per-sensor calibration, program 9-bit thresholds, and register four thermal zones.

## Dependencies
The file depends on `soctherm.h`, Tegra124-compatible thermal binding IDs, and Tegra fuse support. It is compiled into the composite SOCTHERM object under `CONFIG_ARCH_TEGRA_210_SOC`.

## Integration Points
The thermtrip table is the common driver's storage for parsed DT shutdown temperatures. Group descriptors use Tegra210-specific thermtrip and THERMCTL threshold masks but keep the common CPU/GPU/PLL/MEM zone model.

## Risks
Tegra210 threshold grain differs from earlier Tegra114/124/132 data; using the wrong grain would halve or double programmed trip temperatures. The thermtrip table is initialized with invalid IDs, so parsing and lookup behavior must be kept in sync with `soctherm_thermtrips_parse()` and `tsensor_group_thermtrip_get()`.

## Test and Build Signals
Build requires `CONFIG_ARCH_TEGRA_210_SOC` with SOCTHERM enabled. Runtime signals include 500 mC threshold programming, optional use of `nvidia,thermtrips`, successful calibration with the Tegra210 common fuse layout, four thermal zones, and CAR-based throttle enablement.
