# Research: sources/linux/drivers/hwmon/cros_ec_hwmon.c

## Purpose
This platform driver exposes ChromeOS EC thermal and fan data through hwmon. It reads EC memory-map fan/temp values, uses EC commands for PWM control and thermal thresholds, optionally registers fan cooling devices, and preserves manual fan settings across suspend/resume.

## Important APIs and Data Structures
`struct cros_ec_hwmon_priv` stores the EC device, temperature sensor names, usable fan bitmap, support flags, and saved manual fan state. `struct cros_ec_hwmon_cooling_priv` bridges one fan to the thermal cooling framework.

Key helpers include `cros_ec_hwmon_read_fan_speed()`, `cros_ec_hwmon_read_pwm_value()`, `cros_ec_hwmon_read_pwm_enable()`, `cros_ec_hwmon_read_temp()`, `cros_ec_hwmon_read_temp_threshold()`, `cros_ec_hwmon_read()`, `cros_ec_hwmon_write()`, probe helpers for sensors/fans/support, and suspend/resume restore paths.

## Control Flow
Probe reads the EC thermal version from memory map, rejects version 0, allocates state, discovers named temperature sensors, discovers usable fans, checks command-version support for PWM get/set and auto fan control, checks threshold support, registers cooling devices for controllable fans, registers the `cros_ec` hwmon device, and stores drvdata.

Reads return fan speed/fault/target, PWM enable/input, temperature/fault, or temperature thresholds. Temperatures are converted from EC offset-Kelvin encoding to milli-Celsius. Writes allow PWM input only in manual mode and switch PWM enable between manual and automatic. Suspend records manual fan modes and PWM values; resume restores saved manual PWM values, which also re-enters manual mode.

## Dependencies
The driver depends on the ChromeOS EC MFD/platform stack, `cros_ec_cmd()`, `cros_ec_cmd_readmem()`, EC command version queries, hwmon, optional thermal cooling, platform suspend/resume, and EC protocol constants from `cros_ec_commands.h`.

## Integration Points
It binds as platform id `cros-ec-hwmon`. Hwmon exposes up to four fans/PWMs and many temp channels. Fan cooling devices integrate with thermal zones when thermal support and EC fan control are available. Threshold attributes depend on EC command support.

## Risks
Some fan APIs are global rather than per-channel in older EC commands, especially fan target RPM. Visibility does live EC reads for fan target support. Manual PWM writes reject automatic mode, so userspace must switch `pwm*_enable` first. Suspend/resume restore is best-effort and logs warnings on failures.

The local source has duplicated `EC_CMD_PWM_SET_FAN_DUTY` text in `cros_ec_hwmon_set_fan_pwm_val()`, duplicated `if (thermal_version == 0)`, and an incomplete author email string; the first duplicated line is a likely compile error.

## Test/Build Signals
Build should cover ChromeOS EC command headers, hwmon, thermal stubs, and PM pointer use. Runtime tests should verify thermal-version gating, temp sensor name discovery, fan absent/error handling, PWM manual/auto mode transitions, threshold visibility, cooling-device registration, and suspend/resume restoration.
