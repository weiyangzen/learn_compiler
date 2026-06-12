# Research: sources/linux/arch/arm/mach-omap2/pdata-quirks.c

## Purpose
Provides device-tree-era compatibility glue for legacy OMAP boards and drivers that still require platform data, auxiliary data mappings, GPIO lookup tables, or board-specific late init quirks.

## Important APIs/Data Structures
- `struct pdata_init` pairs machine compatible strings with init callbacks.
- `omap_auxdata_lookup[]` maps DT nodes to legacy platform data for MMC, IOMMU, SmartReflex, EMAC, McBSP, `ti,sysc`, pinctrl-single, PRM, and SDMA.
- `ti_sysc_pdata`, `ti_prm_pdata`, and `pcs_pdata` provide platform-data shims for modern interconnect/pinctrl helpers.
- Public hooks are `omap_pcs_legacy_init()` and `pdata_quirks_init()`.

## Control Flow
- Board-specific helpers mutate control registers, register lookup tables, or instantiate legacy devices for selected machines.
- `pdata_quirks_init()` optionally initializes SDRC and McBSP support, applies auxdata quirks, populates selected clock/PRCM nodes early, then populates the full DT using `omap_auxdata_lookup`, and finally applies board-specific pdata quirks.
- `pdata_quirks_check()` scans a `pdata_init` table and executes callbacks whose `compatible` matches the running machine.

## Dependencies
- Depends heavily on DT helpers, GPIO descriptor lookup tables, `omap_device` reset/enable APIs, clockdomain helpers, control-module accessors, and various subsystem-specific platform-data headers.
- Uses `soc.h` and secure helper APIs for board- and device-type-specific behavior.

## Integration Points
- Sits at the intersection of mach-omap2 boot code and drivers that are not fully DT-native.
- Supplies pdata to `ti,sysc`, PRM, SmartReflex, MMC, EMAC, IOMMU, and some board peripherals.
- Called during platform setup before many devices probe.

## Risks
- This file mixes many one-off hardware quirks, so regressions can be board-specific and hard to observe without the exact platform.
- It manipulates control registers and GPIO reset lines directly; wrong values can break boot peripherals before drivers load.
- Because it bridges old and new driver models, cleanup or refactors risk removing still-required compatibility hooks.

## Test/Build Signals
- Build signal is successful compilation under the relevant OMAP board and subsystem configs.
- Runtime signals are correct device population and board bring-up on legacy OMAP2/3/4/DRA7 boards.
- There are no direct tests; validation is primarily boot-time probe success and board-function smoke testing.
