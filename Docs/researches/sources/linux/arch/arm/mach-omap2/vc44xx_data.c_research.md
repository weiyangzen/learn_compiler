# Research: sources/linux/arch/arm/mach-omap2/vc44xx_data.c

## Purpose
OMAP4-specific Voltage Controller data tables. It exports common register metadata, per-rail VC channel descriptors for MPU/IVA/CORE, and default sleep/retention/off voltage targets used during VC initialization.

## Important APIs/Data Structures
Notable structs/types: `omap_vc_common`, `omap_vc_channel`, `omap_vc_param`.
Notable constants/macros: `OMAP4_ON_VOLTAGE_UV`, `OMAP4_ONLP_VOLTAGE_UV`, `OMAP4_RET_VOLTAGE_UV`, `OMAP4_OFF_VOLTAGE_UV`.

## Control Flow
There is no real control flow beyond static initialization. Other OMAP voltage code imports the exported `omap*_vc_*` objects and `omap*_vc_data` policy blocks at boot, then `omap_vc_init_channel()` uses those tables to program register offsets, masks, and default voltage levels.

## Dependencies
Direct include dependencies: `linux/io.h`, `linux/err.h`, `linux/init.h`, `common.h`, `prm44xx.h`, `prm-regbits-44xx.h`, `voltage.h`, `vc.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports.

## Risks
The main hazard is stale static data: mismatched offsets, masks, or ids silently misconfigure hardware.

## Test/Build Signals
## Test/build signals
no dedicated self-test hooks are present; validation is mostly build coverage plus boot-time exercise on matching hardware.
