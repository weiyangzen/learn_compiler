# Research: sources/linux/drivers/iio/common/hid-sensors/Kconfig

## Purpose
This Kconfig file defines common IIO support for HID sensor drivers, split into common attribute processing and trigger/buffer support.

## Important APIs/Data Structures
The key symbols are `HID_SENSOR_IIO_COMMON` and `HID_SENSOR_IIO_TRIGGER`. The common option depends on `HID_SENSOR_HUB` and selects trigger support when `IIO_BUFFER` is enabled. The trigger option depends on HID sensor hub, the common option, and IIO buffering.

## Control Flow
Kconfig presents a "Hid Sensor IIO Common" menu. Enabling common support makes attribute helper code available; enabling trigger support builds buffer/trigger integration for HID sensor IIO drivers.

## Dependencies
It depends on HID sensor hub infrastructure and IIO buffer/trigger subsystems. The adjacent Makefile maps the symbols to objects.

## Integration Points
Individual HID IIO sensor drivers select or depend on these symbols to reuse common parsing, scale, power, and trigger functionality.

## Risks
The conditional `select HID_SENSOR_IIO_TRIGGER if IIO_BUFFER` can make build behavior depend on buffer availability. Incorrect dependencies can expose trigger code without required IIO or HID support.

## Test/Build Signals
Configuration tests should verify common-only and buffer-enabled builds. Module names `hid-sensor-iio-common` and `hid-sensor-trigger` should appear when their symbols are enabled.
