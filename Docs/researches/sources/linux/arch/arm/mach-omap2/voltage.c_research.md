# Research: sources/linux/arch/arm/mach-omap2/voltage.c

## Purpose
Core OMAP voltage-domain manager. It registers voltage domains, exposes lookup/query helpers, chooses the appropriate scaling backend (`vc` or `vp`), normalizes requested voltages against OPP tables, and drives late initialization once clocks are available.

## Important APIs/Data Structures
Notable callable symbols: `LIST_HEAD`, `voltdm_get_voltage`, `pr_warn`, `scale`, `voltdm_reset`, `voltdm_scale`, `ERR_PTR`, `omap_voltage_late_init`.
Notable structs/types: `voltagedomain`, `omap_volt_data`, `omap_voltdm_pmic`, `clk`.

## Control Flow
`voltdm_init()` registers static domain objects supplied by SoC data files. Later `omap_voltage_late_init()` acquires each domain's system-clock rate and selects the active scaling backend: VC bypass scaling if a VC channel exists, VP force-update scaling if a VP exists. `voltdm_reset()` and the internal `voltdm_scale()` normalize requests against `volt_data` before touching hardware.

## Dependencies
Direct include dependencies: `linux/delay.h`, `linux/io.h`, `linux/err.h`, `linux/export.h`, `linux/debugfs.h`, `linux/slab.h`, `linux/clk.h`, `common.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `voltdm_init`, `omap_voltage_late_init`, `omap_vc_init_channel`, `omap_vp_init`.

## Risks
Voltage-scaling bugs are high impact because they can destabilize the soc instead of failing cleanly.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
