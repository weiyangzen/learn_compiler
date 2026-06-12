# Research: sources/linux/drivers/macintosh/windfarm_max6690_sensor.c

## Purpose
`windfarm_max6690_sensor.c` exports the external temperature channel of MAX6690 I2C sensors as Windfarm temperature sensors. It provides ambient/backside, north bridge, and GPU readings used by multiple PowerMac thermal policies.

## Important APIs/Data Structures
`struct wf_6690_sensor` stores the I2C client and embedded `wf_sensor`. `wf_max6690_ops` implements `wf_max6690_get()` and `wf_max6690_release()`. The register constants identify internal and external temperature registers, but only `MAX6690_EXTERNAL_TEMP` is used.

## Control Flow
Probe reads the `hwsensor-location` property, maps known values to `backside-temp`, `north-bridge-temp`, or `gpu-temp`, allocates a sensor object, and registers it. Reads use `i2c_smbus_read_byte_data()` on external temperature register 1 and shift the integer Celsius value into 16.16 fixed point. Removal detaches the client and unregisters the sensor.

## Dependencies
The driver depends on I2C SMBus byte reads, OF location metadata, PowerMac low-I2C headers, and `windfarm.h`.

## Integration Points
`backside-temp` is consumed by desktop and Xserve G5 policy loops; `north-bridge-temp` and `gpu-temp` are consumed by the iMac G5 iSight policy in `windfarm_pm121.c`. Registration goes through Windfarm core notifications and sysfs.

## Risks
Unsupported location strings silently return `-ENXIO` after property parsing, so new board variants need mapping updates. Only integer external temperatures are exported; internal channel data is intentionally unavailable. Firmware is assumed to have initialized the chip.

## Test/Build Signals
Compile coverage requires I2C and OF headers. Runtime tests should validate location-to-name mapping, fixed-point conversion, detached-client `-ENODEV`, and propagation of negative SMBus errors from the read path.
