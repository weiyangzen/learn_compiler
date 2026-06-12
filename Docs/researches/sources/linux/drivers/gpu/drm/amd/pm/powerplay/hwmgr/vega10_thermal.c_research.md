# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_thermal.c

## Purpose

`vega10_thermal.c` implements Vega10 thermal-alert setup, fan-speed reporting, manual fan control, SMC fan-control table upload, multi-GPU fan boost, and thermal controller start/stop routines. It bridges runtime fan/thermal policy stored in `pp_hwmgr` with SOC15 thermal registers and Vega10 SMC feature messages.

## Important APIs and Data Structures

Exported functions include `vega10_thermal_get_temperature()`, `vega10_thermal_stop_thermal_controller()`, `vega10_fan_ctrl_get_fan_speed_info()`, PWM and RPM get/set helpers, static/default mode helpers, SMC fan-control start/stop helpers, `vega10_thermal_disable_alert()`, `vega10_start_thermal_controller()`, `vega10_enable_mgpu_fan_boost()`, and `vega10_thermal_ctrl_uninitialize_thermal_controller()`.

Key local helpers are `vega10_get_current_rpm()`, `vega10_enable_fan_control_feature()`, `vega10_disable_fan_control_feature()`, `vega10_thermal_set_temperature_range()`, `vega10_thermal_initialize()`, `vega10_thermal_enable_alert()`, `vega10_thermal_setup_fan_table()`, and `vega10_thermal_start_smc_fan_control()`.

Important state comes from `hwmgr->thermal_controller.fanInfo`, `hwmgr->thermal_controller.advanceFanControlParameters`, `hwmgr->fan_ctrl_is_in_default_mode`, cached default fan mode/TMIN values, `vega10_hwmgr::smu_features`, `data->smc_state_table.pp_table`, and the PPT-derived `phm_tdp_table`.

## Control Flow

Fan-speed info returns percent support for boards with a fan and RPM support only when the platform says table speed is RPM and tachometer pulses are available. PWM read converts current duty from `FDO_PWM_DUTY` over `FMAX_DUTY100` into a 0-255 value. RPM read uses the SMC `PPSMC_MSG_GetCurrentRpm` path when SMC fan control is supported; otherwise it computes RPM from the tach period and ASIC crystal clock.

Manual PWM writes stop SMC fan control when microcode fan control is active, convert 0-255 speed to a hardware duty value, write `FDO_STATIC_DUTY`, and switch to static PWM mode. Manual RPM writes validate fan presence, RPM bounds, and overflow risk, stop SMC fan control if needed, compute a tach target period, write it, and switch to static RPM mode.

`vega10_start_thermal_controller()` initializes tach/PWM response registers, programs interrupt thresholds from the requested `PP_TemperatureRange` and the PPT software shutdown temperature, enables firmware CTF and thermal interrupt clear bits, uploads fan parameters into the SMC PPTable, and starts SMC fan control when the platform cap allows it.

Stopping the thermal controller disables alerts and restores fan default mode when a fan exists. Uninitialization restores default mode and stops SMC fan control.

## Dependencies

The file includes `vega10_thermal.h`, `vega10_hwmgr.h`, `vega10_smumgr.h`, `vega10_ppsmc.h`, `vega10_inc.h`, `soc15_common.h`, and `pp_debug.h`.

It depends on SOC15 thermal register and field macros, `amdgpu_asic_get_xclk()`, SMC feature toggling through `vega10_enable_smc_features()`, SMC messages through `smum_send_msg_to_smc()` and `smum_send_msg_to_smc_with_parameter()`, and SMC table upload through `smum_smc_table_manager()`.

It also depends on PPT parser output: `hwmgr->thermal_controller` comes from fan/thermal subtables, and `tdp_table->usSoftwareShutdownTemp` comes from the PowerTune table.

## Integration Points

`vega10_processpptables.c` fills fan limits, gains, target temperature, zero-RPM settings, tachometer pulses, and no-fan state consumed here.

The SMC PPTable integration point is `data->smc_state_table.pp_table`. `vega10_thermal_setup_fan_table()` writes fan maximum RPM, throttling RPM, acoustic limit, target temperature, PWM minimum, target GFX clock, fan gains, and zero-RPM thresholds before uploading the table.

The firmware feature integration points are `GNLD_FAN_CONTROL` and `GNLD_FW_CTF`. The hardware integration points are THM registers for fan duty, tach control/status, thermal status, and thermal interrupt control.

## Risks

Several public fan functions return success for no-fan boards while others return errors. Callers must handle these distinctions consistently.

Manual fan operations deliberately stop SMC fan control. Failure to reset with `vega10_fan_ctrl_reset_fan_speed_to_default()` or controller teardown can leave the fan in static mode.

`vega10_fan_ctrl_set_default_mode()` restores `TMIN` by shifting the cached value before passing it to `REG_SET_FIELD()`, while other uses pass unshifted field values. That deserves attention if fan default restoration behaves unexpectedly.

Temperature range programming depends on `hwmgr->pptable` and `tdp_table` being initialized. Starting thermal control before PPT parsing would dereference invalid state.

SMC fan table upload errors are reduced to `-EINVAL` by `vega10_start_thermal_controller()`, losing the original error code.

## Test and Build Signals

Build signals include THM register macro availability, SMC message IDs, `PPTable_t` fields, and the public prototypes in `vega10_thermal.h`.

Runtime validation should cover no-fan boards, tachometer and non-tachometer fans, SMC fan-control supported and unsupported paths, PWM read/write, RPM read/write bounds, thermal alert enable/disable, firmware CTF feature state, and reset from manual fan mode to default.

Fan-table upload should be checked by confirming the SMC accepts the updated PPTable and applies target temperature, gains, zero-RPM thresholds, and multi-GPU throttling RPM after `vega10_enable_mgpu_fan_boost()`.
