# Research: sources/linux/drivers/hwmon/sht4x.c

## Purpose

This file implements an I2C hwmon driver for Sensirion SHT4x humidity and temperature sensors. It exposes temperature, relative humidity, update interval, and SHT4x heater controls through the hwmon core plus extra sysfs attributes.

## Important APIs and Data Structures

`struct sht4x_data` stores the I2C client, cached temperature and humidity, cache timing, heater power/time settings, and heater completion state. `sht4x_read_values()` sends the high precision measurement command, waits for conversion or a pending heater measurement, receives the six-byte response, validates both CRC bytes, and converts raw ticks to millidegrees Celsius and millipercent humidity. The hwmon operations are `sht4x_hwmon_read()`, `sht4x_hwmon_write()`, and `sht4x_hwmon_visible()`. Extra sysfs files are `heater_enable`, `heater_power`, and `heater_time`.

## Control Flow

Probe requires full I2C transfers, allocates state, initializes defaults of 2 second polling, 200 mW heater power, and 1000 ms heater time, builds the CRC table, sends a reset command, and registers hwmon with `devm_hwmon_device_register_with_info()`. Normal reads go through the hwmon callbacks into `sht4x_read_values()`, which returns cached data until `update_interval` expires. Heater enable chooses a command from heater power and duration, rejects disable writes, rejects new heating while still busy, sends the command, and marks a measurement pending.

## Dependencies

The driver depends on the I2C core, hwmon info API, hwmon-sysfs for custom attributes, jiffies timing, sleep helpers, and the kernel CRC8 helper. Device discovery uses I2C IDs and OF compatible `sensirion,sht4x`.

## Integration Points

The hwmon channels are `chip` update interval, `temp1_input`, and `humidity1_input`. The custom attributes integrate SHT4x heater controls outside standard hwmon channel attributes.

## Risks

CRC failures return `-EIO`, so data integrity is guarded, but the state has no mutex around cached values or heater settings. Concurrent sysfs accesses can race update interval and heater state updates. The source snapshot contains a duplicated `if (data->heater_time == 100)` line in `heater_enable_store()`, which is a build risk in this tree. Humidity is not clamped after conversion, so out-of-range raw values can expose values beyond the declared constants.

## Test and Build Signals

Build requires hwmon, I2C, and CRC8 support. Tests should cover reset at probe, full-I2C functionality rejection, CRC failure handling, cache reuse, update interval clamping to at least 2000 ms, heater command selection for all allowed power/time combinations, busy behavior during heating, and compilation of the duplicated conditional in this source snapshot.
