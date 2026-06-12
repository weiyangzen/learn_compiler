# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_thermal.c

## Purpose
This file implements Vega20 thermal and fan-control operations for the PowerPlay hwmgr. It starts and stops SMC fan control, reads and sets fan speed in PWM or RPM modes, reads thermal temperature, programs thermal interrupt ranges, enables/disables alerts, and sends fan target temperature to the SMU.

## Important APIs/Data Structures
- Fan control exports include `vega20_fan_ctrl_get_fan_speed_pwm()`, `vega20_fan_ctrl_set_fan_speed_pwm()`, `vega20_fan_ctrl_get_fan_speed_rpm()`, `vega20_fan_ctrl_set_fan_speed_rpm()`, `vega20_fan_ctrl_start_smc_fan_control()`, and `vega20_fan_ctrl_stop_smc_fan_control()`.
- Thermal exports include `vega20_thermal_get_temperature()`, `vega20_thermal_disable_alert()`, `vega20_thermal_stop_thermal_controller()`, and `vega20_start_thermal_controller()`.
- `struct vega20_hwmgr` provides SMU feature state and the cached `PPTable_t`.
- `struct PP_TemperatureRange` supplies requested alert bounds.
- `struct phm_fan_speed_info` reports supported fan-control modes to generic PowerPlay.

## Control Flow
SMC fan control is enabled or disabled by toggling `GNLD_FAN_CONTROL` through `vega20_enable_smc_features()`. Manual PWM control stops SMC fan control when needed, converts a 0-255 user value into register duty units, writes `FDO_STATIC_DUTY`, and selects static PWM mode. Manual RPM control computes a tach target period from the ASIC crystal clock and writes `CG_TACH_CTRL`, then selects static RPM mode. Temperature reads come from `mmCG_MULT_THERMAL_STATUS`. Thermal startup validates a non-null range, programs interrupt low/high thresholds, enables alert clear bits, and sends the SMU fan target temperature.

## Dependencies
The file depends on THM register offsets and masks through `vega20_inc.h`, SOC15 register access macros, SMU message definitions in `vega20_ppsmc.h`, `vega20_smumgr.h`, `vega20_hwmgr.h`, PowerPlay platform caps, and the parsed `phm_ppt_v3_information` shutdown temperature.

## Integration Points
The functions are wired into `vega20_hwmgr_funcs` for thermal-controller startup/shutdown, firmware CTF alert disabling, fan speed get/set operations, and fan control mode transitions. The temperature helper is also used by sensor reads in `vega20_hwmgr.c`.

## Risks
- Manual fan writes disable microcode fan control, so callers must intentionally restore automatic mode.
- PWM conversion depends on `FMAX_DUTY100`; zero returns `-EINVAL`.
- RPM control rejects zero or overflow-prone speeds, but tach-period precision depends on crystal clock assumptions.
- Alert high bound is clamped by `us_software_shutdown_temp`; bad PPT data can reject otherwise valid ranges.
- The fan target is sourced from the SMU PPTable, which may have been overridden during PPT processing.

## Test/Build Signals
Build signals include valid THM register symbols and SMU message definitions. Runtime signals include successful fan PWM/RPM reads and writes, SMC fan control toggling, correct thermal sensor values in PowerPlay sensors, programmed thermal interrupts, and successful thermal controller startup.
