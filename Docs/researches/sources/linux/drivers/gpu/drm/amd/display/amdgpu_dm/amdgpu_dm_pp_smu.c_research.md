# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_pp_smu.c

## Purpose
This file adapts DC display power-management requests to amdgpu DPM/SMU interfaces. It translates clock, voltage, watermark, display-count, and pstate requests between DM/DC structures and PP/SMU structures.

## Important APIs/Data Structures
Public APIs include `dm_pp_apply_display_requirements`, `dm_pp_get_clock_levels_by_type`, `dm_pp_get_clock_levels_by_type_with_latency`, `dm_pp_get_clock_levels_by_type_with_voltage`, `dm_pp_notify_wm_clock_changes`, `dm_pp_apply_clock_for_voltage_request`, `dm_pp_get_static_clocks`, and `dm_pp_get_funcs`. Important structures include `dm_pp_display_configuration`, `dm_pp_clock_levels`, latency/voltage clock level variants, `dm_pp_static_clock_info`, `pp_smu_funcs`, `pp_smu_wm_range_sets`, and amdgpu PM display config.

## Control Flow
Display requirements are copied into `adev->pm.pm_display_cfg`, converted from kHz to 10 kHz where required, then pushed through `amdgpu_dpm_display_configuration_change` and `amdgpu_dpm_compute_clocks`. Clock queries translate DC clock enums to PP clock enums, query DPM, convert returned levels to DC arrays, and fall back to defaults for some failures. SMU function tables are filled by DCN version: Raven-style callbacks for DCN 1.x, Navi-style callbacks for DCN 2.0, and Renoir-style callbacks for DCN 2.1.

## Dependencies
The file depends on `dm_pp_smu.h`, AMD DPM functions, amdgpu PM structures, DRM logging, and DC context versioning. It assumes `ctx->driver_context` is an `amdgpu_device`.

## Integration Points
DC calls these functions through the PP/SMU abstraction to obtain clock tables, set watermarks, request voltage-backed clocks, enforce display count, and manage memory clock switching. The implementation is a compatibility layer over older DPM and newer SMU paths.

## Risks
Unit conversions between kHz, MHz, and 10 kHz are scattered and easy to break. Unsupported SMU callbacks return mixed conventions (`false`, `PP_SMU_RESULT_UNSUPPORTED`, or no-op success), so callers must handle each path correctly. `dm_pp_apply_power_level_change_request` is unimplemented. Hardware-version switch coverage stops at the listed DCN versions, leaving newer versions to the default error path unless handled elsewhere.

## Test/Build Signals
Build signals include prototype compatibility with DPM and SMU interfaces. Runtime signals include display clock recomputation after modesets, watermarks on Polaris/Raven/Navi/Renoir paths, default clock fallback logs, and correct handling of `-EOPNOTSUPP` from DPM calls.
