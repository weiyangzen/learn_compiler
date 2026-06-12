# Research: sources/linux/include/linux/platform_data/gsc_hwmon.h

## Purpose
This header defines platform data for Gateworks System Controller hwmon channels. It describes per-channel register locations, measurement modes, names, voltage scaling, and fan-controller base information.

## Important APIs/data structures
- `enum gsc_hwmon_mode` defines channel modes for temperature, 24-bit voltage, raw voltage, 16-bit voltage, fan, and a mode sentinel.
- `struct gsc_hwmon_channel` contains register offset, mode, channel name, millivolt offset, and a two-value voltage-divider array.
- `struct gsc_hwmon_platform_data` contains channel count, ADC resolution, voltage reference, fan register base, and a flexible counted `channels[]` array.

## Control flow
Platform setup allocates a platform-data block sized for the channel count. The hwmon driver iterates the counted channel array, reads each I2C register, converts values according to mode/reference/resolution/divider, and exposes named hwmon attributes.

## Dependencies
The header is self-contained apart from standard integer types and uses `__counted_by(nchannels)` for the flexible channel array.

## Integration points
Board setup, I2C GSC access, hwmon sysfs attribute creation, voltage scaling, and fan monitoring integrate through this platform-data block.

## Risks
The flexible array must be allocated with enough space for `nchannels`. Incorrect voltage divider or reference values produce wrong sensor readings. Mode/register mismatches can expose invalid measurements.

## Test/build signals
Build signals include compiler support for the counted flexible-array annotation in this tree. Runtime checks should compare sysfs sensor readings against expected hardware values and verify fan channel register access.
