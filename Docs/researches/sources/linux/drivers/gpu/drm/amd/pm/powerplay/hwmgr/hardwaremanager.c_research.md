# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hardwaremanager.c

## Purpose

`hardwaremanager.c` provides stable `phm_*` wrapper APIs around chip-specific `hwmgr_func` callbacks. It centralizes null checks, VF guards, default thermal limits, display configuration storage, and common clock/power queries.

## Important APIs/data structures

- `PHM_FUNC_CHECK()` validates `struct pp_hwmgr` and its callback table.
- Lifecycle wrappers include `phm_setup_asic()`, `phm_power_down_asic()`, `phm_enable_dynamic_state_management()`, `phm_disable_dynamic_state_management()`, `phm_start_thermal_controller()`, and `phm_stop_thermal_controller()`.
- Power and display wrappers include `phm_set_power_state()`, `phm_apply_state_adjust_rules()`, `phm_store_dal_configuration_data()`, and `phm_notify_smc_display_config_after_ps_adjustment()`.
- Clock wrappers include `phm_get_clock_info()`, `phm_get_current_shallow_sleep_clocks()`, `phm_get_clock_by_type()`, latency/voltage variants, watermarks, display-clock requests, and max-high-clock queries.

## Control flow

Most functions validate inputs, test whether the relevant backend callback exists, then either dispatch or return a neutral value/error. Dynamic-state enable skips redundant DPM enable during suspend/resume under specific SR-IOV/passthrough/Raven conditions. Thermal start initializes a default `PP_TemperatureRange`, lets the backend override it, optionally starts the thermal controller when the platform capability is set, and copies the resulting limits into `adev->pm.dpm.thermal`. Display configuration storage updates deep-sleep DCEFCLK, counts active displays, and passes CC6/P-state settings to the backend.

## Dependencies

The file depends on `hwmgr.h`, `hardwaremanager.h`, `power_state.h`, `pp_debug.h`, AMDGPU device state, SMU manager status via `smum_is_dpm_running()`, SR-IOV/passthrough helpers, and backend callback tables populated by chip-specific hwmgr initialization.

## Integration points

`amd_powerplay.c` uses these wrappers to service public AMD PM callbacks. `hwmgr.c` uses them during hardware init, suspend/resume, and task handling. Chip backends implement the actual callback table behavior while this file preserves a common interface.

## Risks

Return conventions vary: missing optional callbacks often return zero, while required operations return `-EINVAL`. That can hide missing backend functionality in some paths and fail hard in others. `phm_get_clock_info()` ignores its `state` argument for the first minimum-level query and always asks for activity level index zero. Thermal ranges default to 0 to 80 C in millidegrees unless backend overrides them, which may be conservative or inaccurate for a given ASIC.

## Test/build signals

Build signals include successful compilation against all callback declarations. Runtime signals include successful DPM enable/disable, thermal range propagation into `adev->pm.dpm.thermal`, display reconfiguration without errors, and valid clock/fan/power responses through the public PowerPlay API.
