# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/Makefile

## Purpose
Adds generation-specific MPC implementation objects to the AMD display build.

## Important APIs/Data Structures
- Defines `MPC_DCN10`, `MPC_DCN20`, `MPC_DCN30`, `MPC_DCN32`, `MPC_DCN401`, and `MPC_DCN42` object lists.
- Defines `AMD_DAL_MPC_DCN*` path-prefixed variables.
- Appends all selected MPC objects to `AMD_DISPLAY_FILES`.

## Control Flow
All object additions are gated by `CONFIG_DRM_AMD_DC_FP`. Within that block, each generation stanza constructs a path using `$(AMDDALPATH)/dc/mpc/<generation>/` and appends it to the global AMD display object list.

## Dependencies
- Depends on kernel build variables `CONFIG_DRM_AMD_DC_FP`, `AMDDALPATH`, and `AMD_DISPLAY_FILES`.
- References generation-specific MPC object files, including files beyond this work item.

## Integration Points
- Determines whether DCN MPC composition code is compiled into the AMD display driver.
- Controls availability of the DCN10/DCN20 MPC implementations described by the listed source files.

## Risks
- Missing or stale object names cause build failures or omit generation support.
- The entire MPC family is floating-point-config gated here, so config changes affect all generation implementations together.

## Test/Build Signals
- Successful AMD display build is the primary signal.
- Link errors identify missing object files or unresolved generation-specific MPC symbols.
