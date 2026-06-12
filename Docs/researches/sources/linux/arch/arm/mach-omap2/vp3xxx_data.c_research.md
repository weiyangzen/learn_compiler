# Research: sources/linux/arch/arm/mach-omap2/vp3xxx_data.c

## Purpose
SoC-specific Voltage Processor register metadata and static limits. It exports the VP common ops, per-rail VP instance descriptors, and the minimum/maximum voltage limits used by `omap_vp_init()`.

## Important APIs/Data Structures
Notable structs/types: `omap_vp_ops`, `omap_vp_common`, `omap_vp_instance`, `omap_vp_param`.

## Control Flow
This file is table-driven: VP common ops and per-rail register offsets are built at compile time, then consumed by `omap_vp_init()` and `omap_vp_forceupdate_scale()` once the matching voltage domains register themselves.

## Dependencies
Direct include dependencies: `linux/io.h`, `linux/err.h`, `linux/init.h`, `common.h`, `prm-regbits-34xx.h`, `voltage.h`, `vp.h`, `prm2xxx_3xxx.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports.

## Risks
The main hazard is stale static data: mismatched offsets, masks, or ids silently misconfigure hardware.

## Test/Build Signals
## Test/build signals
contains explicit compile-time feature guards.
