# Research: sources/linux/drivers/macintosh/windfarm_lm75_sensor.c

## Purpose
`windfarm_lm75_sensor.c` registers LM75/DS1775 I2C temperature chips as Windfarm sensors. It maps Apple device-tree `hwsensor-location` strings to stable Windfarm sensor names needed by thermal policy drivers.

## Important APIs/Data Structures
`struct wf_lm75_sensor` stores the chip variant flag, initialization state, I2C client, and embedded `wf_sensor`. `wf_lm75_ops` provides `wf_lm75_get()` and `wf_lm75_release()`. The I2C and OF match tables accept `MAC,lm75`, `MAC,ds1775`, `lm75`, and `ds1775`.

## Control Flow
Probe reads `hwsensor-location`, chooses a Windfarm name such as `hd-temp`, `incoming-air-temp`, `optical-drive-temp`, `hard-drive-temp`, `slots-temp`, or CPU inlet names, allocates the sensor object, and registers it. The first read clears the shutdown bit in configuration register 1 and sleeps 200 ms, then temperature register 0 is read and converted into 16.16 fixed-point form. Removal marks the I2C pointer detached and unregisters the sensor.

## Dependencies
The driver depends on I2C SMBus byte/word operations, OF properties, `windfarm.h`, and PowerMac low-I2C headers.

## Integration Points
The generated sensor names feed machine policies such as `windfarm_pm72.c`, `windfarm_pm81.c`, `windfarm_pm91.c`, `windfarm_pm112.c`, `windfarm_pm121.c`, and `windfarm_rm31.c`. Windfarm core notifications allow those policies to bind as sensors appear.

## Risks
Unsupported or missing location strings cause probe failure with `-ENXIO`, so new device-tree naming variants need explicit additions. The read path does not check negative returns from `i2c_smbus_read_byte_data()` before casting the config byte. Temperature conversion assumes the chip's word layout matches the little-endian handling used here.

## Test/Build Signals
Build coverage requires I2C and OF support. Runtime validation should show each expected location becoming exactly one Windfarm sensor and `wf_sensor_get()` returning fixed-point Celsius values. Failure tests should cover missing `hwsensor-location`, detached clients returning `-ENODEV`, and I2C read errors.
