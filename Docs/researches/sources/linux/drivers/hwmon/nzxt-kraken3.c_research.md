# Research: sources/linux/drivers/hwmon/nzxt-kraken3.c

## Purpose
This HID hwmon driver supports newer NZXT Kraken X53/X63/X73, Z53/Z63/Z73, and 2023 Kraken devices. It exposes coolant temperature, pump/fan RPM, pump/fan PWM controls, custom curve sysfs attributes, and firmware version debugfs data.

## Important APIs/data structures
- `enum kinds` distinguishes X53, Z53, and Kraken 2023 protocol variants; `enum pwm_enable` tracks off/manual/curve mode.
- `struct kraken3_channel_info` stores per-channel mode, reported PWM duty, fixed duty, and custom 40-point curves.
- `struct kraken3_data` contains HID state, hwmon/debugfs handles, command buffer, mutexes, completions, cached sensors, channel info, firmware version, fault flag, and freshness timestamp.
- `kraken3_write_expanded()` serializes padded 64-byte HID output reports.
- `kraken3_read_x53()` waits for the first asynchronous status report, while `kraken3_read_z53()` actively requests status for Z/2023 devices.
- `kraken3_write_fixed_duty()` and `kraken3_write_curve()` encode fixed PWM as a curve or upload user-supplied curves.

## Control flow
Probe starts HID with hidraw, classifies the product id, allocates the command buffer, initializes locks/completions, sends initialization commands, optionally requests firmware version, registers hwmon with extra curve groups, and creates debugfs. Raw HID events parse firmware reports or status reports; status parsing updates temperature, RPM, PWM duty, completion state, and fault state. Reads refresh stale data according to device kind, and writes update PWM mode, fixed duty, or curve points.

## Dependencies
The file depends on HID, hwmon, hwmon-sysfs, debugfs, completions, mutexes, spinlocks, jiffies, and unaligned little-endian helpers. It also depends on exact USB product ids and NZXT HID report formats.

## Integration points
It binds as a late-registered `hid_driver` named `nzxt_kraken3`, keeps hidraw enabled, registers hwmon under variant-specific names, supports reset-resume reinitialization under `CONFIG_PM`, and creates debugfs firmware information when available. Its custom curve attributes extend the standard hwmon PWM interface.

## Risks
Different product generations share similar but not identical command layouts; 2023 devices require extra command bytes. Pump duty is clamped to a minimum percent for safety, while fixed duty is implemented as a temperature curve ending at 100% for critical temperature. Completions synchronize HID reports with sysfs reads; incorrect reinitialization or locking can cause stale reads, timeouts, or missed wakeups. Faulty report values `0xff/0xff` suppress parsing and return no data.

## Test/build signals
Build signals require HID, hwmon, debugfs optional support, and PM conditionals. Runtime signals include successful init commands, status reports completing reads, variant-appropriate visible fan/PWM channels, fixed duty writes reflected until next report, curve attributes accepting 40-point data, firmware version debugfs content when reports arrive, and reset-resume restoring reporting.
