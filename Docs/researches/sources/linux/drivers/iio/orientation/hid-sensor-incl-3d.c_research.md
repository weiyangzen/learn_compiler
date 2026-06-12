# Research: sources/linux/drivers/iio/orientation/hid-sensor-incl-3d.c

## Purpose
Implements a HID sensor hub IIO driver for 3D inclinometer sensors exposing tilt X/Y/Z.

## Important APIs/Data Structures
`struct incl_3d_state` stores HID callbacks, common HID sensor attributes, per-axis attribute info, buffered scan data, scale/offset values, and timestamp. `incl_3d_channels[]` defines three modified `IIO_INCLI` channels plus timestamp.

## Control Flow
Probe parses common HID attributes, duplicates channel specs, parses per-axis report metadata, adjusts scan bit widths, installs a HID trigger, registers the IIO device, and registers HID callbacks. Raw reads power the HID sensor, synchronously fetch one report value, and power it off. Callback sample capture fills the scan buffer; send-event pushes a buffered sample when data-ready is set.

## Dependencies
Depends on HID sensor hub, HID sensor trigger/common helpers, IIO core, and IIO buffer support.

## Integration Points
Platform ID `"HID-SENSOR-200086"` binds the driver. It uses HID usage `HID_USAGE_SENSOR_INCLINOMETER_3D` and orientation tilt usages.

## Risks
Raw sample extraction casts `raw_data` to `u32 *`, so report size and alignment assumptions come from HID metadata. A missing report ID returns `-EINVAL`. Timestamp fallback uses current IIO time when no HID timestamp was captured.

## Test/Build Signals
Build requires `HID_SENSOR_HUB` and HID IIO common symbols. Runtime tests should verify raw XYZ reads, scale/offset/sample-frequency/hysteresis attributes, trigger setup, and buffer samples with timestamps.
