# Research: sources/linux/arch/arm/mach-omap2/voltagedomains3xxx_data.c

## Purpose
SoC-family voltage-domain inventory and registration code. It declares the voltage domains present on the target family, attaches SoC-specific VC/VP/VFSM data, selects voltage tables where needed, and registers the domains with `voltdm_init()`.

## Important APIs/Data Structures
Notable callable symbols: `omap3xxx_voltagedomains_init`, `voltdm_init`.
Notable structs/types: `voltagedomain`, `omap_vfsm_instance`.

## Control Flow
Most of the file is static domain description. The only runtime path is the family init function (`omap2xxx_voltagedomains_init()`, `omap3xxx_voltagedomains_init()`, `omap44xx_voltagedomains_init()`, or `omap54xx_voltagedomains_init()`), which optionally picks OPP voltage tables, assigns `vc`/`vp`/`vfsm` pointers and clock names, then hands the array to `voltdm_init()`.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/err.h`, `linux/init.h`, `soc.h`, `common.h`, `prm-regbits-34xx.h`, `omap_opp_data.h`, `voltage.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `voltdm_init`.

## Risks
The main hazard is stale static data: mismatched offsets, masks, or ids silently misconfigure hardware.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); contains explicit compile-time feature guards.
