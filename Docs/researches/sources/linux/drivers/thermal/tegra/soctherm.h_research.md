# Research: sources/linux/drivers/thermal/tegra/soctherm.h

## Purpose
This header defines the shared register offsets, bit masks, calibration structures, SoC descriptor contract, and helper prototypes used by the Tegra SOCTHERM common driver, fuse code, and SoC-specific data files.

## Important APIs and Data Structures
Key structures are `tegra_tsensor_group`, `tegra_tsensor_configuration`, `tegra_tsensor`, `tsensor_group_thermtrips`, `tegra_soctherm_fuse`, `tsensor_shared_calib`, and `tegra_soctherm_soc`. The helper APIs are `tegra_calc_shared_calib()` and `tegra_calc_tsensor_calib()`. The header also conditionally declares `tegra114_soctherm`, `tegra124_soctherm`, `tegra132_soctherm`, and `tegra210_soctherm`.

## Control Flow
The header has no runtime control flow. Its data contracts drive runtime flow in `soctherm.c`: group descriptors select temperature registers, interrupt masks, thermtrip masks, threshold masks, PDIV, and hotspot offsets; sensor descriptors select MMIO bases and fuse offsets; the SoC descriptor ties all tables together for probe.

## Dependencies
The header depends on Linux integer types via including C files, DT binding IDs supplied by SoC-specific files, and configuration symbols for conditional extern declarations. Register constants are shared with `soctherm-fuse.c` and the SoC descriptors.

## Integration Points
This is the central integration point between common SOCTHERM code and chip data. The Makefile links descriptor objects according to architecture config, `soctherm.c` consumes `tegra_soctherm_soc`, and `soctherm-fuse.c` consumes fuse and sensor structures.

## Risks
Any mismatch between masks, shifts, group IDs, and the hardware register layout can corrupt thermal readings or hardware shutdown thresholds. Because the SoC descriptor contains raw pointers to static arrays, array counts must match the actual tables. Conditional externs must stay aligned with the Makefile and OF match table.

## Test and Build Signals
Compile-time signals include clean builds for all supported SoC configs and no unresolved descriptor symbols. Runtime validation should confirm each group maps to the expected thermal-zone ID and that threshold, interrupt, PDIV, and hotspot programming observed through debugfs matches the descriptor fields.
