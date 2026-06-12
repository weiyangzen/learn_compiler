# Research: sources/linux/drivers/hwmon/sht3x.c

## Purpose
This I2C hwmon driver supports Sensirion SHT3x/SHT85 humidity-temperature sensors and STS3x temperature-only sensors. It exposes input readings, programmable temp/humidity limits, alarms, heater control, repeatability, update interval, and debugfs serial number.

## Important APIs/Data Structures
- `struct sht3x_data` stores I2C client, chip type, locks, mode, selected command, wait time, repeatability, serial number, cached readings, and limit caches.
- Command tables define single-shot, periodic, break, heater, status, serial, and limit commands.
- `mode_to_update_interval[]` maps periodic modes to update intervals; mode 0 is single-shot.
- `limits_update()` reads four packed temperature/humidity limit registers; `limit_write()` writes packed limits with CRC8.
- `sht3x_channel_info` declares chip update interval, temp attributes, and humidity attributes.

## Control Flow
Probe requires full I2C support, clears status, allocates state, initializes defaults and CRC table, waits before reading limits, registers hwmon with extra heater/repeatability attributes, and reads the serial number into debugfs. Reads update cached input values based on mode interval: single-shot sends a measurement command and waits; periodic sends the readout command only when due. Writes can change update interval, limits, heater, or repeatability. Changing interval breaks existing periodic mode if needed, sends the new periodic command, and updates selected command/wait behavior.

## Dependencies
The driver depends on full I2C transfers, CRC8 table support, debugfs, hwmon, jiffies, mutexes, and I2C ID match data.

## Integration Points
Hwmon exposes standard temp/humidity/chip attributes plus sysfs `heater_enable` and `repeatability`. STS3x hides humidity attributes through `is_visible`. Debugfs exposes `serial_number` under the I2C client debugfs directory.

## Risks
Measurement responses and status reads do not validate CRC bytes except for limit writes computing CRC. `repeatability_store()` changes repeatability without reselecting periodic command when already in periodic mode. `heater_enable_store()` returns raw `i2c_master_send()` length on success instead of `count`, which is atypical for sysfs stores. Periodic-mode cache timing must align with selected measurement rate.

## Test/Build Signals
Build should include I2C, hwmon, debugfs, and CRC8. Runtime tests should cover SHT3x versus STS3x visibility, single-shot and periodic modes, update interval transitions, all limit reads/writes and clamping, heater/repeatability sysfs behavior, alarms from status register, serial debugfs creation, and I2C short-transfer errors.
