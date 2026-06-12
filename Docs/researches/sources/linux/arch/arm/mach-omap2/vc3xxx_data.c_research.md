# Research: sources/linux/arch/arm/mach-omap2/vc3xxx_data.c

## Purpose
OMAP3-specific Voltage Controller register descriptions and default voltage policy values. It binds PRM register offsets/masks to exported `omap3_vc_*` channel objects and provides default ON/RET/OFF microvolt targets.

## Important APIs/Data Structures
Notable structs/types: `omap_vc_common`, `omap_vc_channel`, `omap_vc_param`.
Notable constants/macros: `OMAP3_ON_VOLTAGE_UV`, `OMAP3_ONLP_VOLTAGE_UV`, `OMAP3_RET_VOLTAGE_UV`, `OMAP3_OFF_VOLTAGE_UV`.

## Control Flow
There is no real control flow beyond static initialization. Other OMAP voltage code imports the exported `omap*_vc_*` objects and `omap*_vc_data` policy blocks at boot, then `omap_vc_init_channel()` uses those tables to program register offsets, masks, and default voltage levels.

## Dependencies
Direct include dependencies: `linux/io.h`, `linux/err.h`, `linux/init.h`, `common.h`, `prm-regbits-34xx.h`, `voltage.h`, `vc.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports.

## Risks
The main hazard is stale static data: mismatched offsets, masks, or ids silently misconfigure hardware.

## Test/Build Signals
## Test/build signals
no dedicated self-test hooks are present; validation is mostly build coverage plus boot-time exercise on matching hardware.
