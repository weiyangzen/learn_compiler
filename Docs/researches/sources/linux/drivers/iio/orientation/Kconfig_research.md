# Research: sources/linux/drivers/iio/orientation/Kconfig

## Purpose
Defines Kconfig options for HID-based IIO orientation sensors.

## Important APIs/Data Structures
`CONFIG_HID_SENSOR_INCLINOMETER_3D` builds the 3D inclinometer driver. `CONFIG_HID_SENSOR_DEVICE_ROTATION` builds the quaternion device-rotation driver. Both depend on `HID_SENSOR_HUB` and select HID/IIO common trigger and buffer support.

## Control Flow
No runtime logic. The menu exposes build choices under "Inclinometer sensors".

## Dependencies
Both options depend on `HID_SENSOR_HUB` and select `IIO_BUFFER`, `HID_SENSOR_IIO_COMMON`, and `HID_SENSOR_IIO_TRIGGER`; rotation does not separately select `IIO_TRIGGERED_BUFFER`.

## Integration Points
The local Makefile maps these symbols to `hid-sensor-incl-3d.o` and `hid-sensor-rotation.o`.

## Risks
Missing selected HID sensor common components would break build/link for the implementation files. The menu title covers orientation/inclinometer devices together.

## Test/Build Signals
Set each option to `y` or `m` and confirm the respective driver object/module is built with HID sensor hub support enabled.
