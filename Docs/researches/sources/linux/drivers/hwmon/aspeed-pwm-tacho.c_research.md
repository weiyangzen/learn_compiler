# Research: sources/linux/drivers/hwmon/aspeed-pwm-tacho.c

## Purpose
- Implements the older ASPEED AST2400/AST2500 PWM and fan tachometer hwmon driver.
- Exposes up to eight PWM controls and up to sixteen fan tachometer inputs through manual hwmon sysfs groups.
- Supports optional thermal cooling devices driven by per-fan `cooling-levels` from device tree.

## Important APIs/Data Structures
- `struct aspeed_pwm_tacho_data` stores the MMIO-backed regmap, reset, clock frequency, presence bitmaps, type/PWM/tach configuration arrays, cooling-device pointers, sysfs groups, and a mutex protecting shared tach result registers.
- `struct type_params` describes type M/N/O clock and tach control registers; `struct pwm_port_params` maps PWM A-H to enable/type/duty fields and control registers.
- Register helper functions program global clocking, PWM clock values, PWM enable/type/duty, tach type values, tach channel enable, and tach source selection.
- `aspeed_set_pwm_port_fan_ctrl()` maps an 8-bit PWM sysfs value to hardware duty timing and enables/disables the PWM output.
- `aspeed_get_fan_tach_ch_rpm()` triggers a tach measurement, waits for completion, and converts raw counts to RPM.
- `aspeed_pwm_cool_ops` maps thermal cooling states to PWM control values.

## Control Flow
- Probe maps MMIO, allocates state, initializes a custom regmap over MMIO, deasserts reset with devm cleanup, clears tach source registers, reads clock rate, enables the controller clock, initializes type M defaults, parses each child fan node, and registers hwmon groups.
- Each child fan node supplies `reg` for PWM port, optional `cooling-levels`, and `aspeed,fan-tach-ch` entries for tach channels.
- Fan creation enables the PWM port, assigns default type M, initializes duty to full speed, registers cooling if configured, and binds tach channels to the PWM source.
- Sysfs PWM writes call `aspeed_set_pwm_port_fan_ctrl()`; reads return cached PWM control values.
- Sysfs fan reads serialize tach measurement through `tach_lock`, trigger the selected channel, wait based on configured measurement period, read shared result, and convert to RPM.

## Dependencies
- Depends on platform/OF probing, custom MMIO regmap callbacks, reset and clock frameworks, hwmon legacy group registration, thermal cooling device APIs, mutexes, and device-tree child parsing.
- Compatible strings are `aspeed,ast2400-pwm-tacho` and `aspeed,ast2500-pwm-tacho`.
- Uses manual `SENSOR_DEVICE_ATTR_*` arrays for `pwm1`-`pwm8` and `fan1_input`-`fan16_input`.

## Integration Points
- Integrates with hwmon through `devm_hwmon_device_register_with_groups()` and visibility callbacks that hide absent PWM/tach channels.
- Integrates with thermal zones by registering cooling devices for fan child nodes with `cooling-levels`.
- Device tree child nodes define the hardware topology: PWM port number, tach channels, and optional cooling state table.
- The custom regmap wrapper provides a common update_bits/read/write interface over the controller's memory-mapped registers.

## Risks
- Tach measurement uses a shared trigger/result register, so `tach_lock` is required; any unprotected future access could corrupt readings.
- Many channel relationships are encoded in arrays indexed by PWM port, type, or tach channel; invalid device-tree values can cause wrong routing or out-of-range access.
- PWM values are cached in `pwm_port_fan_ctrl`; direct register changes outside this driver would not be reflected in sysfs reads.
- Measurement delay is derived from configured type timing; wrong clock/divider/unit values can produce stale or incomplete tach reads.

## Test/Build Signals
- Build validates regmap callbacks, hwmon sysfs attributes, thermal cooling APIs, and OF child iteration.
- Runtime tests should verify PWM visibility and writes for configured ports, fan input visibility for configured tach channels, and RPM changes with fan speed.
- Device-tree validation should cover invalid `reg`, invalid tach channel values, missing `aspeed,fan-tach-ch`, and cooling-level registration.
- Thermal tests should confirm cooling state changes update PWM duty and cached sysfs values consistently.
