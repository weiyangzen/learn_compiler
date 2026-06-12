# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_thermal.h

## Purpose
This header defines Vega20 thermal/fan constants, a temperature snapshot structure, and the external thermal and fan-control functions implemented by `vega20_thermal.c`.

## Important APIs/Data Structures
- `struct vega20_temperature` groups edge, hotspot, HBM, VR, liquid, and PLX temperature fields.
- Thermal constants define alert masks, min/max readable temperatures, alert bounds, and fan static modes.
- Exported temperature/thermal functions include `vega20_thermal_get_temperature()`, `vega20_start_thermal_controller()`, `vega20_thermal_stop_thermal_controller()`, and `vega20_thermal_disable_alert()`.
- Exported fan functions include PWM/RPM get/set helpers, fan speed capability reporting, and SMC fan-control start/stop helpers.

## Control Flow
The header has no runtime flow. It allows the Vega20 hwmgr callback table to reference thermal/fan functions, and it allows implementation files to share fan mode constants and thermal bounds.

## Dependencies
It depends on `hwmgr.h` for `struct pp_hwmgr`, `struct phm_fan_speed_info`, and `struct PP_TemperatureRange` visibility through the PowerPlay include graph. The implementation depends on Vega20 SMU and THM register definitions.

## Integration Points
`vega20_hwmgr.c` uses these declarations to install fan and thermal callbacks and to read hotspot temperature. The constants are consumed by `vega20_thermal.c` when programming alert ranges and selecting static PWM/RPM modes.

## Risks
- The `struct vega20_temperature` is a local type contract but is not the same as the SMU metrics table; consumers must not assume it is automatically populated by firmware.
- Static fan mode numeric values must match hardware register expectations.
- Alert min/max constants are broad; actual safe limits are further constrained by PPT data during runtime.

## Test/Build Signals
Build signals include successful compilation of `vega20_thermal.c` and `vega20_hwmgr.c` against these prototypes. Runtime signals include working thermal controller callbacks, fan speed reporting, fan mode switching, and sensor temperature reads.
