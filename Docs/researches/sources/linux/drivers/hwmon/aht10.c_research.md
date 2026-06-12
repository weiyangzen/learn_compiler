# Research: sources/linux/drivers/hwmon/aht10.c

## Purpose
- Implements an I2C hwmon driver for Aosong AHT10, AHT20, and DHT20 temperature and humidity sensors.
- Exposes temperature, relative humidity, and chip update interval through the modern `hwmon_device_register_with_info()` interface.
- Enforces the datasheet-oriented minimum poll interval so normal reads reuse cached values instead of heating the sensor with excessive measurements.

## Important APIs/Data Structures
- `enum aht10_variant` distinguishes AHT10, AHT20, and DHT20 probe-time behavior.
- `struct aht10_data` stores the `i2c_client`, minimum/previous poll times, cached temperature and humidity, measurement frame size, CRC enablement, and initialization command.
- `aht10_init()` sends the variant-specific init command and checks the status byte for calibration/busy state.
- `aht10_read_values()` sends the measurement command, waits for conversion, optionally validates CRC8, decodes the 20-bit humidity/temperature fields, and updates cached millidegree/millipercent values.
- `aht10_hwmon_read()`, `aht10_hwmon_write()`, and `aht10_hwmon_visible()` implement the hwmon callbacks for `temp1_input`, `humidity1_input`, and `update_interval`.

## Control Flow
- I2C or OF matching supplies the variant to `aht10_probe()`.
- Probe checks full I2C functionality, allocates `struct aht10_data`, selects AHT10 versus AHT20/DHT20 frame size and CRC settings, initializes the sensor, performs one initial measurement, and registers the hwmon device.
- Runtime hwmon reads call either `aht10_temperature1_read()` or `aht10_humidity1_read()`, both of which call `aht10_read_values()` before returning cached data.
- `aht10_read_values()` returns immediately if the configured interval has not elapsed; otherwise it performs an I2C send, sleeps for measurement completion, receives the frame, validates it, and converts raw sensor fields.
- `update_interval` writes are clamped to at least 2000 ms.

## Dependencies
- Depends on Linux I2C core APIs, hwmon info-channel registration, `ktime` helpers, sleep/delay helpers, bit macros, and CRC8 support.
- Device discovery is through `aht10_id[]` and `aht10_of_match[]` with compatibles `aosong,aht10`, `aosong,aht20`, and `aosong,dht20`.
- Uses raw `i2c_master_send()` and `i2c_master_recv()` rather than SMBus helpers because the sensor protocol is command/frame based.

## Integration Points
- Integrates with the hwmon subsystem through `struct hwmon_chip_info` and channel declarations for chip, temperature, and humidity.
- Integrates with device tree and normal I2C device-id based binding through module device tables.
- The cached poll interval affects all consumer reads through sysfs or other hwmon users because both temperature and humidity share a single measurement transaction.

## Risks
- There is no explicit mutex around cached fields or I2C transactions, so simultaneous hwmon reads can race and issue overlapping sensor commands.
- AHT20/DHT20 CRC support relies on a global CRC table initialized during probe; multiple devices of different variants share that table.
- The conversion math is integer-only and hardware-format specific; mistakes in bit slicing or scaling directly produce wrong user-visible values.
- Returning cached values before the first successful read would be risky, but probe forces an initial measurement and fails if it cannot read.

## Test/Build Signals
- Build coverage validates hwmon callback signatures, I2C match data casts, and CRC8 declarations.
- Runtime signals include successful module autoload from I2C/OF IDs, readable `temp1_input`, `humidity1_input`, and writable `update_interval`.
- AHT20/DHT20 hardware should exercise CRC failure handling by returning `-EIO` on corrupted frames.
- Polling faster than two seconds should show stable cached values rather than repeated I2C measurement traffic.
