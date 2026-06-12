# Research: sources/linux/drivers/iio/temperature/hid-sensor-temperature.c

## Purpose
`hid-sensor-temperature.c` is a platform IIO driver for HID environmental temperature sensors exposed through the HID sensor hub framework.

## Important APIs/Data Structures
`struct temperature_state` stores common HID sensor attributes, temperature report metadata, an aligned scan buffer, scale components, precision, and offset. `temperature_channels` defines an `IIO_TEMP` channel with raw, offset, scale, sampling frequency, and hysteresis attributes plus a timestamp. `temperature_callbacks` connects HID hub sample capture and event notification.

## Control Flow
Probe allocates an IIO device, parses common HID sensor attributes, duplicates the channel template, parses the temperature report descriptor, adjusts scan bits to match report size, computes scale, sets up the HID IIO trigger, registers callbacks with the sensor hub, and registers the IIO device. Raw reads power the sensor, synchronously fetch the environmental temperature value, and power it down. HID callback flow stores incoming samples in `scan.temperature_data`; when the hub signals an event and data-ready is set, the driver pushes the scan buffer with a timestamp.

## Dependencies
The driver depends on HID sensor hub APIs, HID IIO common helpers, HID sensor trigger helpers, IIO buffer support, platform devices, and HID usage constants.

## Integration Points
Platform ID `HID-SENSOR-200033` binds this driver. It imports the `IIO_HID` namespace and uses `hid_sensor_pm_ops` for power management. Userspace interacts through IIO raw/scale/offset/frequency/hysteresis attributes and buffered samples.

## Risks
Sample capture casts `raw_data` directly to `s32 *`, so report size and alignment assumptions matter. Scale and sign handling depend on parsed HID report metadata. Callback registration uses a global callback structure with `pdev` assigned during probe, so this pattern must remain compatible with the HID sensor framework expectations.

## Test/Build Signals
Build requires `HID_SENSOR_HUB`, `HID_SENSOR_IIO_COMMON`, `HID_SENSOR_IIO_TRIGGER`, and IIO buffer support. Runtime signals include report parsing success, correct scan bit width, synchronous raw reads, writable sampling frequency and hysteresis via HID helpers, trigger setup/removal, and buffered event delivery.
