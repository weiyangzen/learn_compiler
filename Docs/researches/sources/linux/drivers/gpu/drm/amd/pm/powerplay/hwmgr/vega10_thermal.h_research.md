# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_thermal.h

## Purpose

`vega10_thermal.h` declares the Vega10 thermal and fan-control interface used by the Vega10 PowerPlay hardware manager. It exposes temperature reading, fan information, manual PWM/RPM control, SMC fan-control start/stop, thermal alert control, controller lifecycle, and multi-GPU fan boost.

## Important APIs and Data Structures

`struct vega10_temperature` groups multiple sensor readings: edge, hotspot, HBM, VR SOC, VR memory, liquid 1/2, and PLX temperatures. The listed implementation file does not use this struct directly, but it documents the sensor set relevant to Vega10 thermal management.

Macros define alert masks, valid temperature reading and alert ranges, and fan-control mode IDs: `FDO_PWM_MODE_STATIC` for percent/static PWM and `FDO_PWM_MODE_STATIC_RPM` for RPM target mode.

The public functions include `vega10_thermal_get_temperature()`, `vega10_thermal_stop_thermal_controller()`, fan-speed info/get/set/reset helpers, `vega10_thermal_ctrl_uninitialize_thermal_controller()`, SMC fan-control start/stop, `vega10_thermal_disable_alert()`, `vega10_start_thermal_controller()`, and `vega10_enable_mgpu_fan_boost()`.

## Control Flow

This header contains no implementation. The exposed API supports a lifecycle in which callers initialize and start the thermal controller with a temperature range, query or override fan speed at runtime, reset fan control back to default or SMC control, optionally apply multi-GPU throttling RPM, and stop or uninitialize the controller during shutdown.

The mode constants are passed into the implementation's static-mode setter to select PWM or RPM behavior.

## Dependencies

The header includes `hwmgr.h` for `struct pp_hwmgr`, `struct phm_fan_speed_info`, and `struct PP_TemperatureRange`.

The implementation depends on Vega10 hwmgr backend state, SMC feature management, SMC table upload, and SOC15 THM registers, but the header intentionally exposes only generic PowerPlay-facing types.

## Integration Points

The API is consumed by Vega10 hwmgr lifecycle and user-control paths that need fan or thermal operations without knowing the THM register details.

`vega10_start_thermal_controller()` integrates parser-provided fan/thermal data, a caller-provided temperature range, SMC fan-control setup, and hardware thermal interrupt setup. The fan-speed APIs integrate sysfs-style fan controls with the same underlying hardware/SMC paths.

## Risks

`struct vega10_temperature` provides multiple sensor fields, but the exported `vega10_thermal_get_temperature()` returns a single integer temperature. Callers must not assume the struct is populated by that API.

The static mode constants are raw hardware mode IDs. Passing an unsupported value to `vega10_fan_ctrl_set_static_mode()` is not constrained by the header.

Several functions return `int` but have mixed no-fan semantics in the implementation, so callers should not treat all nonzero returns as the same class of failure without context.

## Test and Build Signals

Build validation should catch drift in `struct phm_fan_speed_info`, `struct PP_TemperatureRange`, and the exported function signatures.

Runtime signals include successful thermal controller start/stop, valid temperature units, correct fan capability reporting, stable PWM/RPM manual control, reset to default behavior, thermal alert disable behavior, and multi-GPU fan boost table updates.
