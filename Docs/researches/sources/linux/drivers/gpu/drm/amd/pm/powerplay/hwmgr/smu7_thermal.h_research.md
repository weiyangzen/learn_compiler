# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_thermal.h

## Purpose

This header defines the SMU7 thermal/fan-control public interface and constants. It provides alert-mask, temperature-limit, and fan-mode definitions shared between the thermal implementation and SMU7 hardware-manager callers.

## Important APIs/Data Structures

- Alert masks: `SMU7_THERMAL_HIGH_ALERT_MASK` and `SMU7_THERMAL_LOW_ALERT_MASK` select high and low thermal interrupt mask bits.
- Temperature bounds: `SMU7_THERMAL_MINIMUM_TEMP_READING`, `SMU7_THERMAL_MAXIMUM_TEMP_READING`, `SMU7_THERMAL_MINIMUM_ALERT_TEMP`, and `SMU7_THERMAL_MAXIMUM_ALERT_TEMP` constrain sensor and alert programming.
- Fan static modes: `FDO_PWM_MODE_STATIC` selects percent/PWM static mode and `FDO_PWM_MODE_STATIC_RPM` selects RPM static mode.
- Public functions cover temperature readout, thermal controller start/stop/uninitialize, thermal alert disable, SMC fan-control start/stop, fan-speed info/read/write in PWM or RPM, default-mode restore, and static-mode selection.

## Control Flow

- The header has no executable flow, but it defines the expected lifecycle: start the thermal controller with a `PP_TemperatureRange`, use fan getters/setters while active, and stop or uninitialize to restore default fan behavior.
- Manual fan speed changes flow through static-mode helpers. SMC-controlled fan behavior is entered or left through `smu7_fan_ctrl_start_smc_fan_control` and `smu7_fan_ctrl_stop_smc_fan_control`.
- Alert handling uses the declared disable function directly and the implementation's private enable helper during controller startup.

## Dependencies

- The header includes `hwmgr.h` for `struct pp_hwmgr`, `struct phm_fan_speed_info`, `struct PP_TemperatureRange`, and related PowerPlay types.
- It relies on fixed-width integer types exposed through the kernel and included PowerPlay headers.
- The function declarations are implemented by `smu7_thermal.c`.

## Integration Points

- SMU7 hardware-manager function tables can point fan and thermal callbacks at these APIs.
- Sysfs or power-management control paths can use the fan-speed APIs to expose percent and RPM controls.
- Thermal policy setup passes `struct PP_TemperatureRange` into `smu7_start_thermal_controller` to program hardware alert limits.

## Risks

- The constants are in Celsius-like hardware units before the implementation converts to PowerPlay temperature units. Callers must pass the units expected by each function, not the raw alert constants.
- RPM support is only valid when board fan metadata reports tachometer support. The declarations do not express that runtime capability.
- The header exposes both low-level mode switches and higher-level reset/start operations. Calling them out of lifecycle order can leave the fan under manual control.

## Test/Build Signals

- Build signal: any file including this header should resolve `hwmgr.h` types and link against `smu7_thermal.c`.
- Runtime signal: thermal-controller startup should use the declared range type, and manual PWM/RPM sysfs paths should use the matching declared setters and getters.
- Teardown signal: stop and uninitialize paths should restore default fan mode on boards with fans.
