# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_common_ipblock_data.c

## Purpose
Defines reusable hwmod class descriptors for common display IP blocks, specifically DSS and RFBI, for OMAP2+ platforms.

## Important APIs/Data Structures
- `omap2_dss_sysc` and `omap2_rfbi_sysc` are `struct omap_hwmod_class_sysconfig` instances describing register offsets, flags, idle modes, and sysconfig field layouts.
- `omap2_dss_hwmod_class` and `omap2_rfbi_hwmod_class` are exported `struct omap_hwmod_class` objects.
- `omap2_dss_hwmod_class` attaches the `omap_dss_reset` callback for display reset handling.

## Control Flow
- No executable logic; the file provides shared class metadata.
- Downstream hwmod instances point at these class objects when describing concrete DSS/RFBI modules.

## Dependencies
- Depends on `omap_hwmod.h` and `omap_hwmod_common_data.h` for class and sysconfig types plus shared field layouts.
- Relies on the display stack for `omap_dss_reset`.

## Integration Points
- Referenced by OMAP2/3 hwmod descriptions for DSS-related blocks.
- Bridges shared sysconfig layout data to concrete hwmod classes that the hwmod core understands.

## Risks
- Reset hook or sysconfig offset mistakes can break display bring-up across multiple SoCs.
- Since the class objects are reused, changes here can have cross-platform side effects.

## Test/Build Signals
- Build signal is successful linking of DSS/RFBI hwmod consumers.
- Runtime signal is correct display subsystem reset and idle programming during boot and driver probe.
