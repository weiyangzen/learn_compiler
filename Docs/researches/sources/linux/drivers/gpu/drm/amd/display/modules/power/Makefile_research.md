# Research: sources/linux/drivers/gpu/drm/amd/display/modules/power/Makefile

## Purpose
This Makefile contributes the power helper object to the AMD display build.

## Important APIs/Data Structures
- `MOD_POWER = power_helpers.o` defines the local object list.
- `AMD_DAL_MOD_POWER` prefixes the object path with `$(AMDDALPATH)/modules/power/`.
- `AMD_DISPLAY_FILES += $(AMD_DAL_MOD_POWER)` adds the object to the global AMD display build list.

## Control Flow
The file performs static make variable aggregation only. It has no feature conditionals.

## Dependencies
It depends on parent build variables `AMDDALPATH` and `AMD_DISPLAY_FILES`.

## Integration Points
This is the build integration point for `power_helpers.c`, allowing ABM, PSR, and Replay helper functions to link into the display driver.

## Risks
If this file is omitted from the parent build or path variables are wrong, callers of power helper APIs will fail to link. Adding new source files under `modules/power` requires updating the object list.

## Test/Build Signals
The direct build signal is `power_helpers.o` appearing in `AMD_DISPLAY_FILES` and compiling. Link failures for `dmcu_load_iram()`, `mod_power_calc_psr_configs()`, or Replay helpers indicate integration problems.
