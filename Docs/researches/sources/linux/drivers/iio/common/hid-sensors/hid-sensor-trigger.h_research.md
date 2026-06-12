# Research: sources/linux/drivers/iio/common/hid-sensors/hid-sensor-trigger.h

## Purpose
This header declares the HID sensor IIO trigger and power-management interface used by HID IIO sensor drivers.

## Important APIs/Data Structures
It forward-declares `struct hid_sensor_common` and `struct iio_dev`, declares `hid_sensor_pm_ops`, and declares setup/remove/power APIs: `hid_sensor_setup_trigger()`, `hid_sensor_remove_trigger()`, and `hid_sensor_power_state()`.

## Control Flow
The header has no runtime flow. Consumer drivers include it to set up triggers during probe, remove them during teardown, and wire PM operations into their device drivers.

## Dependencies
It includes PM and runtime PM headers because the declared PM ops and users normally integrate with those APIs.

## Integration Points
The implementation is `hid-sensor-trigger.c`; HID IIO sensor drivers depend on this declaration contract.

## Risks
The header exposes only forward declarations, so consumers must include other HID sensor headers for the full common state definition. API signature changes require updates across all HID IIO drivers.

## Test/Build Signals
Build failures in HID IIO drivers are the primary signal for interface drift. Runtime validation is indirect through successful trigger setup and PM behavior.
