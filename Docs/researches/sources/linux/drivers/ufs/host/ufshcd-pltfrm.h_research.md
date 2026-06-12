# Research: sources/linux/drivers/ufs/host/ufshcd-pltfrm.h

## Purpose
This header declares the shared platform UFS glue interface and host power-parameter structure used by platform-specific UFS host drivers.

## Important APIs and Data Structures
`struct ufs_host_params` stores TX/RX lane counts, HS/PWM gears, PWM and HS power modes, HS rate, and desired working mode. Public functions are `ufshcd_negotiate_pwr_params()`, `ufshcd_init_host_params()`, `ufshcd_parse_gear_limits()`, `ufshcd_pltfrm_init()`, `ufshcd_pltfrm_remove()`, and `ufshcd_populate_vreg()`. Constants `UFS_PWM_MODE` and `UFS_HS_MODE` encode the desired mode.

## Control Flow
The header defines no executable path. Drivers initialize `struct ufs_host_params`, optionally parse DT gear/rate limits, negotiate against device capabilities, and call the platform init/remove helpers from their probe/remove functions.

## Dependencies
It includes platform device declarations and UFSHCD core declarations. The implementation depends on OF, clocks, OPP, regulators, and runtime PM, but those are hidden behind the declared functions.

## Integration Points
Every platform UFS host driver in this subset uses `ufshcd_pltfrm_init()` or related helpers as the boundary to the generic UFSHCD core. The host-parameter helpers are used by variant power-change negotiation code such as Qualcomm.

## Risks
The defaults supplied by `ufshcd_init_host_params()` are policy decisions; drivers must override them for hardware with fewer lanes, lower gears, or different HS rate. Adding fields to `struct ufs_host_params` requires corresponding updates in the implementation and callers.

## Test and Build Signals
Build signals include all platform UFS drivers compiling against the prototypes. Runtime validation is indirect through successful platform probe, correct power negotiation, and expected behavior of DT gear/rate limits.
