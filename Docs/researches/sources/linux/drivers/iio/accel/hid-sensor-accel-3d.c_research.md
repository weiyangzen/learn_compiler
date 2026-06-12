# Research: sources/linux/drivers/iio/accel/hid-sensor-accel-3d.c

## Purpose

This platform driver exposes HID sensor hub 3D acceleration and gravity usages as IIO devices. It parses HID report descriptors, maps HID fields to IIO channels, supports raw reads and sample-frequency/hysteresis writes, and pushes report samples into IIO buffers.

## Important APIs/Data Structures

`struct accel_3d_state` stores HID callbacks, common HID sensor attributes, per-axis attribute info, scan buffer, scale, offset, and timestamp. `accel_3d_channels[]` and `gravity_channels[]` define separate IIO channel sets for acceleration and gravity usages. `accel_3d_read_raw()` and `accel_3d_write_raw()` delegate raw/config access to HID sensor helper APIs.

## Control Flow

Probe allocates an IIO device, selects accel or gravity channel templates by HID usage, parses common attributes, duplicates channel specs, parses per-axis report info, initializes trigger support, registers the IIO device, and registers HID hub callbacks. `capture_sample` stores incoming X/Y/Z or timestamp values in the scan buffer. `send_event` pushes the completed scan when data-ready is set, using either HID timestamp conversion or current IIO time.

## Dependencies

The driver depends on HID sensor hub callbacks, common HID sensor trigger/PM helpers, IIO core/buffer support, and platform devices named by HID sensor usage IDs.

## Integration Points

The platform IDs are `HID-SENSOR-200073` for 3D acceleration and `HID-SENSOR-20007b` for gravity. It integrates with `hid_sensor_setup_trigger()`, `sensor_hub_register_callback()`, `hid_sensor_pm_ops`, and HID sensor scale/frequency/hysteresis helpers.

## Risks

The sample capture path casts raw HID bytes directly to `u32` or `int64_t`, so descriptor size/alignment assumptions matter. Channel realbits are adjusted from report size, but storage is capped at `u32`. Event push depends on atomic data-ready state from common attributes; missed callback ordering could drop or duplicate samples.

## Test/Build Signals

Build with HID sensor hub and IIO HID support. Runtime checks include probe for both acceleration and gravity usages, descriptor parsing, raw reads for all axes, scale/offset/sample-frequency/hysteresis sysfs behavior, triggered buffer capture, timestamp conversion, and callback removal on driver remove.
