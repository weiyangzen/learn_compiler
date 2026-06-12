# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_powertune.c

## Purpose
This file implements the Vega20 powertune/power-control helpers used by the hardware-manager backend. It validates requested TDP adjustments and sends power-limit or overdrive-percentage changes to the SMU when the relevant platform capability or SMU feature is active.

## Important APIs/Data Structures
- `vega20_set_power_limit(struct pp_hwmgr *hwmgr, uint32_t n)` sends `PPSMC_MSG_SetPptLimit` when the PPT SMU feature is enabled.
- `vega20_validate_power_level_request()` checks a requested TDP percentage against `hwmgr->platform_descriptor.TDPLimit`.
- `vega20_power_control_set_level()` converts `platform_descriptor.TDPAdjustment` plus `TDPAdjustmentPolarity` into a signed adjustment and sends it through `PPSMC_MSG_OverDriveSetPercentage`.
- `struct vega20_hwmgr` supplies the `GNLD_PPT` SMU feature state.
- `struct phm_platform_descriptor` supplies TDP limits, adjustment value, and polarity.

## Control Flow
The hwmgr backend calls `vega20_power_control_set_level()` during DPM enablement after SMU features are enabled and DPM tables are initialized. If `PHM_PlatformCaps_PowerContainment` is present, the code computes a positive or negative adjustment percentage and sends it to firmware. `vega20_set_power_limit()` is exposed through the hwmgr function table for later power-limit updates and is a no-op if firmware PPT management is not enabled.

## Dependencies
The file depends on `hwmgr.h`, `vega20_hwmgr.h`, `vega20_smumgr.h`, `vega20_ppsmc.h`, `hardwaremanager.h` macros via included headers, and SMU messaging helpers. It relies on platform caps configured from PPT/VBIOS and registry defaults.

## Integration Points
Its functions are published by `vega20_powertune.h` and wired into `vega20_hwmgr_funcs` through `.set_power_limit` and the DPM bring-up call to `vega20_power_control_set_level()`. It is also coupled to PPT processing because TDP and OD limits are populated from the PowerPlay table.

## Risks
- `vega20_validate_power_level_request()` ignores the absolute adjustment argument and only checks the percentage against `TDPLimit`.
- The signed adjustment is cast to `uint32_t` before being sent to the SMU, so firmware must interpret the two's-complement value as intended.
- `vega20_set_power_limit()` silently succeeds when PPT is disabled, which can hide unsupported hardware or firmware configurations.

## Test/Build Signals
Build signals include correct prototypes against `vega20_powertune.h` and SMU message definitions. Runtime signals include successful power-limit writes, no SMU assertion failures during DPM enablement, and user-visible power control behavior respecting PPT/PowerContainment capability.
