# Research: sources/linux/drivers/hwmon/abituguru.c

## Purpose

This file implements the Linux hwmon driver for the sensor block in first and second revision Abit uGuru chips. The chip is exposed through legacy ISA I/O ports at base `0x00e0`, and the driver turns voltage, temperature, fan tachometer, alarm, beep, shutdown, and automatic fan PWM settings into hwmon-style sysfs attributes. It intentionally does not implement CPU/RAM voltage or frequency control because the hardware protocol was reverse engineered and lacks full public specifications.

## Important APIs and Data Structures

The central state is `struct abituguru_data`. It stores the registered hwmon device, an `update_lock` that serializes all I/O-port protocol traffic, the uGuru I/O base, cached sensor values and settings, alarm bytes, detected bank layout, PWM settings, and dynamically generated `sensor_device_attribute_2` entries plus backing name storage.

The file uses several register-bank constants: `ABIT_UGURU_ALARM_BANK`, `ABIT_UGURU_SENSOR_BANK1`, `ABIT_UGURU_SENSOR_BANK2`, and `ABIT_UGURU_FAN_PWM`. Bank 1 may contain voltage, temperature, or not-connected entries; bank 2 contains fan tachometers; the PWM bank contains fan control settings. Conversion constants scale raw 8-bit values into millivolts, millidegrees Celsius, RPM, PWM duty, and temperature trip points.

Public module parameters include `force`, `bank1_types`, `fan_sensors`, `pwms`, and `verbose`. These override detection or diagnostic behavior. The exported user interface is built from dynamically copied sysfs templates for `in*`, `temp*`, `fan*`, `pwm*`, and `name`.

## Control Flow

Module initialization runs `abituguru_detect()` unless forced, registers a `platform_driver`, allocates a single platform device with an I/O resource for `0x00e0..0x00e4`, and binds `abituguru_probe()`.

Probe allocates `struct abituguru_data`, initializes locking, reads the entire hardware state, detects bank 1 sensor types in a BIOS-like probe order, detects how many fan sensors and PWM outputs are credible, dynamically creates sysfs attributes, and registers the hwmon device. Bank 1 type detection is active: it temporarily writes alarm settings to force voltage or temperature alarms, waits for hardware sampling, reads alarm/status fields, and restores original settings. Fan and PWM count detection is read-only and rejects implausible settings to avoid exposing writes to nonexistent hardware.

Runtime reads go through `abituguru_update_device()`, which refreshes cached alarms, bank 1 values/settings, and bank 2 fan values at most once per second. It tolerates a small number of transient timeouts before treating the cache as failed. Sysfs store functions convert user units to raw register bytes, update the cache under `update_lock`, write the complete relevant settings block, and roll back the cached byte if the hardware write fails.

The low-level protocol is implemented by `abituguru_ready()`, `abituguru_send_address()`, `abituguru_read()`, and `abituguru_write()`. They poll `DATA` status values, transfer bank/sensor addresses, read or write `CMD`, and require a `0xac` acknowledgement after ready/write sequences.

## Dependencies

The driver depends on Linux platform-device, hwmon, hwmon-sysfs, DMI, mutex, jiffies, delay/scheduler, and raw port I/O APIs. It uses `inb_p()`, `outb()`, `request_region()`/platform resources through the platform-device layer, and classic `device_create_file()` sysfs registration rather than the newer `hwmon_device_register_with_info()` channel API.

## Integration Points

The module integrates with hwmon through `hwmon_device_register()` and with userspace through manually created sysfs files on the platform device. It integrates with platform power management via simple suspend/resume operations that lock around hardware access and force reinitialization of the uGuru communication state on resume. DMI/manual detection gates module loading; the `force` module parameter can override failed detection.

## Risks

The largest risk is unsafe access to legacy I/O ports on unsupported boards. False detection or forced loading can write to hardware that is not an Abit uGuru. The bank 1 detection procedure temporarily changes sensor alarm settings and must restore them correctly; the code treats failed restoration as fatal because invalid uGuru settings may hang BIOS setup screens. Dynamic sysfs name generation depends on fixed maximum counts and buffer-size macros. The driver also exposes hardware writes for thresholds and fan control, so incorrect detection of fan/PWM count could modify unrelated uGuru memory.

Timeout handling is deliberately tolerant because the device sometimes stalls, but repeated stalls make sysfs reads fail with `-EIO`. The code uses older manual sysfs lifecycle handling, which increases cleanup-path complexity compared with devm-managed groups.

## Test and Build Signals

Build coverage requires this file to compile as part of the Linux hwmon driver set with platform, hwmon, and I/O-port support enabled. Runtime validation requires actual Abit uGuru revision 1 or 2 hardware or a faithful I/O-port emulator. Useful smoke signals are successful module load, a `found Abit uGuru` log, hwmon registration, stable reads from generated `in*`, `temp*`, `fan*`, and `pwm*` attributes, successful threshold writes with cache rollback on induced failures, and suspend/resume without stuck `update_lock` or stale communication state.
