# Research: sources/linux/drivers/macintosh/windfarm_ad7417_sensor.c

## Purpose
`windfarm_ad7417_sensor.c` registers AD7417-based CPU ambient, diode, voltage, and current sensors with the Windfarm thermal framework on supported PowerMac G5/RackMac systems.

## Important APIs/Data Structures
- `struct wf_ad7417_priv` stores the I2C client, cached config, CPU index, MPU calibration data, five `wf_sensor` objects, kref, and mutex.
- Sensor ops `wf_ad7417_temp_ops` and `wf_ad7417_adc_ops` implement `get_value` and release callbacks.
- `wf_ad7417_add_sensor()` creates named sensors such as `cpu-amb-temp-0` and `cpu-current-1`.
- `wf_ad7417_driver` is an I2C driver for `MAC,ad7417` / OF compatible `ad7417`.

## Control Flow
Module init limits registration to `PowerMac7,2`, `PowerMac7,3`, or `RackMac3,1`. Probe reads `hwsensor-location` to choose CPU A/B, obtains MPU diode calibration with `wf_get_mpu()`, allocates state, initializes the AD7417 config registers, and registers five Windfarm sensors. Temperature reads fetch register 0 and convert 8.8 fixed-point to 16.16. ADC reads select a channel, wait for conversion, read register 4, convert raw values using MPU/calibration constants, and retry transient I2C failures. Remove unregisters sensors and releases the private object through krefs.

## Dependencies
It depends on I2C, OF properties, Windfarm core APIs from `windfarm.h`, and MPU calibration helpers from `windfarm_mpu.h`. Value units use Windfarm's 16.16 fixed-point convention.

## Integration Points
The driver contributes sensor objects to Windfarm control loops. Other Windfarm modules discover them through core registration/notifier events and consume values through `wf_sensor_get()`.

## Risks
CPU identification depends on string prefixes `CPU A` and `CPU B` in `hwsensor-location`. The code casts the I2C byte buffer as `__le16 *` but uses `be16_to_cpup()`, which is suspicious and should be reviewed carefully for sparse/endian correctness. Failed `kasprintf()` for sensor names is not explicitly checked before registration. I2C errors return `-1` rather than a specific errno.

## Test/Build Signals
Build requires Windfarm, I2C, and MPU helper definitions. Runtime signals include probe only on supported machines, five registered sensors per AD7417 chip, sane 16.16 temperature/current/voltage readings, retry logs only under I2C trouble, and clean unregister/release on removal.
