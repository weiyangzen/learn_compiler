# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_powertune.h

## Purpose
This header publishes the small Vega20 powertune interface used by the hwmgr backend and any local callers that need to validate or apply power-limit and TDP adjustment settings.

## Important APIs/Data Structures
- `vega20_set_power_limit(struct pp_hwmgr *hwmgr, uint32_t n)` sets the SMU PPT limit when supported.
- `vega20_power_control_set_level(struct pp_hwmgr *hwmgr)` applies the current platform TDP adjustment to firmware.
- `vega20_validate_power_level_request(struct pp_hwmgr *hwmgr, uint32_t tdp_percentage_adjustment, uint32_t tdp_absolute_value_adjustment)` validates requested power adjustment values.
- The only referenced data structure in this header is the opaque `struct pp_hwmgr`; callers must include a definition before using the functions in a compiled translation unit.

## Control Flow
There is no direct runtime flow in the header. It enables `vega20_hwmgr.c` to call powertune helpers during DPM initialization and to expose `vega20_set_power_limit()` through the generic hwmgr callback table.

## Dependencies
This header assumes the caller has access to PowerPlay core types and integer typedefs, normally through `hwmgr.h` or related include chains. The implementations depend on Vega20 SMU message definitions and platform descriptor fields.

## Integration Points
The main integration point is `vega20_hwmgr_funcs.set_power_limit` and the DPM enable path in `vega20_hwmgr.c`. The API links user-facing power-limit controls to firmware messages without exposing Vega20 private backend fields in the header.

## Risks
- The prototypes expose policy operations but not their support conditions; callers must understand that some functions are no-ops or capability-gated.
- Missing direct include of `hwmgr.h` means include order matters unless callers already provide `struct pp_hwmgr` and integer types.
- Validation is separate from application, so callers must explicitly invoke it if needed.

## Test/Build Signals
Build signals include successful compilation of `vega20_hwmgr.c` and `vega20_powertune.c` with matching prototypes. Runtime signals include correct application of power limit and TDP adjustment callbacks without SMU command failures.
