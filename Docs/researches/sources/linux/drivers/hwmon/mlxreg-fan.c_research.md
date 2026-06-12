# Research: sources/linux/drivers/hwmon/mlxreg-fan.c

## Purpose
`mlxreg-fan.c` is a platform hwmon and thermal cooling driver for Mellanox/NVIDIA register-mapped fan controllers. It exposes up to 24 tachometers and four PWM controls, with optional cooling-device registration.

## Important APIs/Data Structures
- `struct mlxreg_fan_tacho` stores per-tachometer register, fault mask, presence register, shift, and connection state.
- `struct mlxreg_fan_pwm` stores per-PWM register, connection state, thermal/hwmon state tracking, and cooling device.
- `struct mlxreg_fan` stores device, regmap, platform data, tachometer/PWM arrays, drawer geometry, and RPM formula parameters.
- `mlxreg_fan_config()` parses `mlxreg_core_platform_data` labels and capability registers to build connected channels.
- `mlxreg_fan_cooling_ops` maps thermal states 0-10 to PWM duty values.

## Control Flow
Probe retrieves platform data and parent regmap, allocates state, parses tacho/PWM/conf entries, registers hwmon, and optionally registers one thermal cooling device per connected PWM. Reads of fan input check drawer presence, read tach registers, return zero for absent or fault values, and convert raw counts to RPM. PWM writes validate duty range and either write directly or coordinate with thermal cooling state so hwmon cannot lower duty below the thermal request.

## Dependencies
The driver depends on platform data from `linux/platform_data/mlxreg.h`, regmap, hwmon, and optionally thermal. It binds as platform driver `mlxreg-fan`.

## Integration Points
Channel availability is entirely platform-data driven. Labels containing `tacho`, `pwm`, or `conf` select parsing behavior. Capability registers can represent counters or bitmasks, and presence registers can mark fan drawers absent. Thermal cooling devices are named `mlxreg_fan`, `mlxreg_fan1`, etc.

## Risks
The PWM array bounds check compares `pwm_num` against `MLXREG_FAN_MAX_TACHO` instead of `MLXREG_FAN_MAX_PWM`, which risks out-of-bounds writes if platform data contains too many PWM entries. The presence-bit calculation using `rol32(channel, shift) / tachos_per_drwr` is subtle. Platform label parsing uses substring matches, so malformed labels can select unintended paths. Hwmon and thermal state arbitration is stateful and depends on previous writes.

## Test/Build Signals
Build with platform data, regmap, hwmon, and thermal variants. Runtime tests should cover capability-filtered tacho/PWM visibility, fan absence returning zero RPM, fault mask behavior, PWM duty min/max validation, cooling state arbitration, drawer count validation, and excessive PWM platform data.
