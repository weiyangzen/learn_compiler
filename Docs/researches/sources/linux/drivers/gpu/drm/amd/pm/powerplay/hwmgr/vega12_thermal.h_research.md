# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_thermal.h

## Purpose
`vega12_thermal.h` declares the Vega12 thermal and fan-control interface used by the hardware manager and defines temperature/fan constants shared with the implementation.

## Important APIs/data structures
- `struct vega12_temperature` groups edge, hotspot, HBM, VR SOC, VR memory, liquid sensor, and PLX temperature readings, although this structure is not actively used by the listed implementation file.
- Alert and reading constants define high/low alert masks, minimum and maximum readable temperatures, and minimum and maximum alert thresholds.
- `FDO_PWM_MODE_STATIC` and `FDO_PWM_MODE_STATIC_RPM` define fan mode numeric constants.
- Public functions cover temperature read, thermal controller stop/start, fan speed capability reporting, RPM read, default fan reset, SMU fan-control start/stop, and alert disable.

## Control flow
- The header has no executable control flow.
- `vega12_hwmgr.c` calls the declared functions through its `pp_hwmgr_func` table and direct sensor paths.
- `vega12_thermal.c` implements the declarations by combining SMU messages with SOC15 thermal register access.

## Dependencies
- Includes `hwmgr.h` for `struct pp_hwmgr`, `struct phm_fan_speed_info`, and `struct PP_TemperatureRange`.
- The declarations rely on standard kernel integer types provided by the broader kernel include environment.

## Integration points
- This header is the contract between the Vega12 hwmgr and the thermal implementation.
- Generic PowerPlay thermal and fan hooks reach these functions through `vega12_hwmgr_funcs`.
- Sensor reads for GPU temperature and fan metrics depend on these declarations.

## Risks
- `struct vega12_temperature` may drift from actual SMU metrics fields because it is not used in the implementation paths covered here.
- Fan mode constants are raw numeric values with no enum type safety.
- Any signature change must be mirrored in `vega12_hwmgr.c` function-table assignments and `vega12_thermal.c` definitions.

## Test/build signals
- Compilation confirms all declared functions match their definitions and the function-table assignments.
- Runtime validation is indirect through thermal controller start/stop, GPU temperature sensor reads, fan RPM reads, and fan-control mode transitions.
