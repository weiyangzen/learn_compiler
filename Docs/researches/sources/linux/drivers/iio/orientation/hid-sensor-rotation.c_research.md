# Research: sources/linux/drivers/iio/orientation/hid-sensor-rotation.c

## Purpose
Implements HID sensor hub IIO support for device, relative, and geomagnetic orientation sensors reporting quaternions.

## Important APIs/Data Structures
`struct dev_rot_state` stores HID callbacks/common attributes, quaternion report metadata, a scan structure with four quaternion values and duplicated timestamps, scale/offset, and timestamp. `dev_rot_channels[]` exposes one `IIO_ROT` quaternion channel plus timestamp.

## Control Flow
Probe chooses the IIO device name based on HID usage, parses common attributes, duplicates and adjusts channel metadata, installs a HID trigger, registers IIO, and registers callbacks. `read_raw_multi` returns four cached quaternion values. Capture callbacks update quaternion data or timestamp; event callbacks push the scan buffer when data-ready.

## Dependencies
Depends on HID sensor hub, HID sensor trigger/common helpers, IIO multi-value raw callbacks, and IIO buffers.

## Integration Points
Binds platform IDs `"HID-SENSOR-20008a"`, `"HID-SENSOR-20008e"`, and `"HID-SENSOR-2000c1"`. Integrates with `hid_sensor_pm_ops`.

## Risks
The scan buffer intentionally stores two timestamps for ABI regression compatibility, so layout must not be casually changed. Quaternion capture has special handling for 16-bit element reports versus full-size data. Raw reads return cached callback data rather than synchronously requesting HID values.

## Test/Build Signals
Build requires HID IIO symbols. Runtime tests should confirm naming per usage, four-value raw reads, scale/offset/sample-frequency/hysteresis attributes, and buffer layout compatibility.
