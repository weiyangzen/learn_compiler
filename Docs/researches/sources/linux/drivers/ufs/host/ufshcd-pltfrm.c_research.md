# Research: sources/linux/drivers/ufs/host/ufshcd-pltfrm.c

## Purpose
This file is the shared platform-bus glue for UFS host controllers. It parses platform resources, clocks, regulators, lanes, OPP tables, and host power limits, then allocates and initializes the generic UFSHCD core for platform drivers.

## Important APIs and Data Structures
Exported APIs include `ufshcd_pltfrm_init()`, `ufshcd_pltfrm_remove()`, `ufshcd_populate_vreg()`, `ufshcd_negotiate_pwr_params()`, `ufshcd_init_host_params()`, and `ufshcd_parse_gear_limits()`. `struct ufs_host_params` from `ufshcd-pltfrm.h` captures host lane, gear, power-mode, HS rate, and desired working-mode constraints.

## Control Flow
`ufshcd_pltfrm_init()` maps MMIO resource 0, obtains IRQ 0, allocates a `struct ufs_hba`, attaches variant ops, parses clock data from `freq-table-hz`, parses regulators, initializes lane count, optionally parses `operating-points-v2`, then calls `ufshcd_init()` and enables runtime PM. OPP parsing is mutually exclusive with `freq-table-hz` and builds the UFS clock list before deriving min/max frequencies. Removal gets runtime PM, calls `ufshcd_remove()`, disables runtime PM, and drops the reference.

## Dependencies
The file depends on platform device resources, OF properties, clock framework, regulator descriptors from UFSHCD, OPP core, runtime PM, UFSHCD core, and UniPro constants.

## Integration Points
Qualcomm, Renesas, Rockchip, SPRD, and other platform UFS drivers call `ufshcd_pltfrm_init()` from probe and `ufshcd_pltfrm_remove()` from remove. Variant drivers also use the exported host-parameter helpers to derive supported power modes and parse DT gear limits.

## Risks
`freq-table-hz` and `operating-points-v2` are incompatible; bad DT data fails probe. Missing clocks or regulators may be treated as always enabled in some cases, which must match board reality. Power negotiation returns `-ENOTSUPP` if a host requests HS but the device does not support it. Runtime PM is enabled only after `ufshcd_init()`, so variant code must not assume it earlier unless it manages its own refs.

## Test and Build Signals
Build requires UFS platform glue and OF/clock/OPP/regulator APIs. Runtime signals include successful MMIO/IRQ acquisition, clock/regulator parsing, OPP table setup when present, correct `lanes-per-direction`, successful `ufshcd_init()`, and clean remove without runtime PM imbalance warnings.
