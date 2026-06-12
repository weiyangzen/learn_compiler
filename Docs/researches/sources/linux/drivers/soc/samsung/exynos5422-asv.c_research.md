# Research: sources/linux/drivers/soc/samsung/exynos5422-asv.c

## Purpose
This file implements Adaptive Supply Voltage setup for Exynos5422 CPU clusters. It selects voltage-frequency tables from chip ID fuses/package fields, computes an ASV group, applies per-cluster voltage offsets, and provides an OPP voltage callback used by the generic Exynos ASV layer.

## Important APIs/data structures
`asv_arm_table` and `asv_kfc_table` hold voltage tables for Cortex-A15 ARM and Cortex-A7 KFC clusters. `__asv_limits` maps IDS/HPM fuse thresholds to ASV groups. `exynos5422_asv_init()` is the exported entry point. The code fills `struct exynos_asv_subsys` entries for `EXYNOS_ASV_SUBSYS_ID_ARM` and `EXYNOS_ASV_SUBSYS_ID_KFC`, including `cpu_dt_compat`, table dimensions, table buffer, base voltage, and high/low voltage offsets.

## Control flow
Initialization reads `EXYNOS_CHIPID_REG_PKG_ID`, chooses bin2 and speed-group behavior from either `asv->of_bin` or package bits, computes `asv->group` from `EXYNOS_CHIPID_REG_AUX_INFO` and package IDS bits, parses the table index, and configures offset voltages. It selects table index 3 for bin2 or a package-selected table for normal bins. The OPP callback checks the OPP level, reads the ASV voltage cell for the selected group, then adds the high or low offset depending on the original DT voltage.

## Dependencies
The implementation depends on regmap access to the Exynos chipid block, ASV framework types from `exynos-asv.h`, bit-field macros from `exynos5422-asv.h`, and OPP data already described in devicetree.

## Integration points
`exynos5422_asv_init()` is called by Exynos ASV core code when Exynos5422 ASV support is enabled. It updates only OPPs that already exist in devicetree, so CPU frequency drivers remain the consumer-visible integration point.

## Risks
The voltage tables are dense hardware calibration data; table-index, unit, or row-count mistakes can overvolt, undervolt, or hide valid OPPs. Mixed MHz/kHz-looking first-column values across tables require consumers to follow the ASV table contract exactly. Fuse parsing failures fall back to group 0 behavior.

## Test/build signals
Build coverage requires `CONFIG_EXYNOS_ASV_ARM` and chipid/regmap dependencies. Runtime validation should confirm selected ASV group/table/bin2 values, updated CPU OPP voltages for both Cortex-A15 and Cortex-A7 compatibles, and stable cpufreq operation under load and low-power transitions.
