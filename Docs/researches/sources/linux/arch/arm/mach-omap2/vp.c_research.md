# Research: sources/linux/arch/arm/mach-omap2/vp.c

## Purpose
Implements the OMAP Voltage Processor runtime. It programs VP timing/error parameters, updates per-OPP error-gain settings, performs force-update scaling transactions, and exposes enable/disable hooks used by SmartReflex or the voltage core.

## Important APIs/Data Structures
Notable callable symbols: `_vp_set_init_voltage`, `uv_to_vsel`, `read`, `__ffs`, `write`, `omap_vp_init`, `pr_err`, `max`.
Notable structs/types: `voltagedomain`, `omap_vp_instance`, `omap_volt_data`.

## Control Flow
`omap_vp_init()` derives timeout/wait/limit fields from PMIC capabilities and the system clock, then writes VP configuration registers. Runtime scaling through `omap_vp_forceupdate_scale()` reuses VC pre/post-scale helpers, clears pending transaction-done state, stages a new init voltage, forces an update, polls for completion, then clears force/interrupt state. `omap_vp_enable()` and `omap_vp_disable()` wrap the same register block for SmartReflex-managed operation.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/init.h`, `common.h`, `voltage.h`, `vp.h`, `prm-regbits-34xx.h`, `prm-regbits-44xx.h`, `prm44xx.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `omap_vp_init`.

## Risks
Uses polling and timing-sensitive waits, which are fragile across silicon revisions and difficult to exercise automatically; voltage-scaling bugs are high impact because they can destabilize the soc instead of failing cleanly.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
