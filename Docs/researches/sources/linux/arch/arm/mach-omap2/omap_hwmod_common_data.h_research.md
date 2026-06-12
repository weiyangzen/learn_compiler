# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_common_data.h

## Purpose
Declares shared hwmod objects, OCP interface descriptors, hwmod classes, and display attributes that are defined elsewhere in mach-omap2 and reused across multiple OMAP SoC data files.

## Important APIs/Data Structures
- `extern struct omap_hwmod ...` declarations cover common OMAP2xxx modules such as L3/L4 fabrics, timers, UARTs, DSS blocks, GPIO, McSPI, GPMC, RNG, SHAM, and AES.
- `extern struct omap_hwmod_ocp_if ...` declarations expose shared interconnect links.
- `extern struct omap_hwmod_class ...` forward declarations expose reusable class descriptors.
- `extern struct omap_dss_dispc_dev_attr omap2_3_dss_dispc_dev_attr` exposes display capability metadata.

## Control Flow
- Header-only file with no runtime logic.
- It acts as the contract between common hwmod definition units and SoC-specific registration units.

## Dependencies
- Includes `omap_hwmod.h` for hwmod types and `common.h` / `display.h` for related platform data types.

## Integration Points
- Included by SoC-specific hwmod sources, especially `omap_hwmod_81xx_data.c` and `omap_hwmod_common_ipblock_data.c`.
- Enables shared data reuse without duplicating object definitions across source files.

## Risks
- Declaration drift is the main risk: if the header and definitions diverge, consumers can compile with incorrect assumptions.
- Because many symbols are global, namespace collisions or removal of a shared declaration can affect a wide range of mach-omap2 data files.

## Test/Build Signals
- Build signal is successful compilation of all consumers and lack of unresolved or type-mismatched externs.
- There are no runtime tests tied directly to this header; runtime confidence comes from the modules that consume the declared objects.
