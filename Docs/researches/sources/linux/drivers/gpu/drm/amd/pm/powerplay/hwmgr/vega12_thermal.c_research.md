# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_thermal.c

## Purpose
`vega12_thermal.c` implements Vega12 thermal and fan-control helpers for the PowerPlay hardware manager. It reads edge temperature from thermal registers, programs thermal interrupt thresholds, enables/disables thermal alerts, reports fan capabilities and RPM, sends fan target temperature to the SMU, and starts or stops SMU-managed fan control.

## Important APIs/data structures
- `vega12_thermal_get_temperature()` reads `mmCG_MULT_THERMAL_STATUS`, extracts `CTF_TEMP`, and converts it to PowerPlay temperature units.
- `vega12_start_thermal_controller()` validates a temperature range, programs thermal interrupts, sets the SMU fan target temperature, and starts fan control.
- `vega12_thermal_stop_thermal_controller()` and `vega12_thermal_disable_alert()` disable thermal alerts.
- `vega12_fan_ctrl_get_fan_speed_info()` advertises RPM read/write support and no percent read/write support.
- `vega12_fan_ctrl_get_fan_speed_rpm()` queries RPM through `PPSMC_MSG_GetCurrentRpm`.
- `vega12_fan_ctrl_start_smc_fan_control()`, `vega12_fan_ctrl_stop_smc_fan_control()`, and `vega12_fan_ctrl_reset_fan_speed_to_default()` expose fan-control lifecycle behavior.
- Private helpers include `vega12_thermal_set_temperature_range()`, `vega12_thermal_enable_alert()`, `vega12_thermal_setup_fan_table()`, and `vega12_thermal_start_smc_fan_control()`.

## Control flow
- Fan speed reads call `vega12_get_current_rpm()`, which sends `PPSMC_MSG_GetCurrentRpm` to the SMU and returns `-EINVAL` on message failure.
- Thermal startup first clamps the requested low/high thresholds against file constants and the PPTable software shutdown temperature, writes `mmTHM_THERMAL_INT_CTRL`, enables interrupt clear bits in `mmTHM_THERMAL_INT_ENA`, sends `PPSMC_MSG_SetFanTemperatureTarget` using `FanTargetTemperature` from the backend SMU PPTable, then starts SMU fan control if microcode fan control is enabled.
- Thermal stop writes zero to the thermal interrupt enable register.
- Fan-control feature enable/disable helpers are compiled as no-ops because the actual SMU feature toggling code is inside `#if 0`; the public start/stop functions still check `GNLD_FAN_CONTROL` support before calling them.

## Dependencies
- Depends on `vega12_thermal.h` for public declarations and temperature constants.
- Depends on `vega12_hwmgr.h` for `struct vega12_hwmgr`, SMU feature indices, and backend SMU table storage.
- Depends on `vega12_smumgr.h` and `vega12_ppsmc.h` for SMU message transport and message IDs.
- Depends on `vega12_inc.h` and `soc15_common.h` for thermal register offsets, masks, and SOC15 read/write macros.
- Uses `PP_ASSERT_WITH_CODE()`, `PP_TEMPERATURE_UNITS_PER_CENTIGRADES`, and PowerPlay platform capability macros.

## Integration points
- `vega12_hwmgr.c` wires these functions into `pp_hwmgr_func` for thermal startup/shutdown, fan speed info, fan speed RPM, fan reset, fan control mode, sensor temperature reads, and firmware CTF disable.
- The fan table setup uses `data->smc_state_table.pp_table`, which is filled by Vega12 PPTable parsing and SMU table initialization.
- Thermal interrupt programming relies on `hwmgr->pptable` containing `phm_ppt_v3_information->us_software_shutdown_temp`.
- SMU fan-control support depends on `data->smu_features[GNLD_FAN_CONTROL]`, initialized and updated by the hwmgr SMU feature flow.

## Risks
- The feature enable/disable functions currently do nothing because code is disabled under `#if 0`; callers may believe fan control is toggled when only higher-level state changes.
- `vega12_thermal_get_temperature()` masks the raw field to 9 bits and does not sign-extend, so negative or special hardware encodings are not represented.
- `vega12_thermal_start_smc_fan_control()` ignores the return value from `vega12_fan_ctrl_start_smc_fan_control()`.
- Temperature range setup depends on a valid `hwmgr->pptable`; calling it before PPTable initialization would dereference invalid state.
- Fan target setup returns the raw SMU message result; startup maps any failure to `-EINVAL`, losing detailed error information.

## Test/build signals
- Build validation should confirm THM register macros and SMU message IDs are available for Vega12.
- Runtime thermal startup should produce valid writes to `THM_THERMAL_INT_CTRL` and `THM_THERMAL_INT_ENA`, and successful `PPSMC_MSG_SetFanTemperatureTarget`.
- Sensor validation should compare `AMDGPU_PP_SENSOR_GPU_TEMP` values against hardware telemetry and verify RPM reads through fan sysfs or metrics.
- Error-path tests should cover null temperature range, invalid min/max range after clamping, failed SMU RPM query, and failed fan target message.
