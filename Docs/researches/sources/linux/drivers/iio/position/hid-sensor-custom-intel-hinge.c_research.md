# Research: sources/linux/drivers/iio/position/hid-sensor-custom-intel-hinge.c

## Purpose
Implements an Intel custom HID sensor hub IIO driver exposing hinge, screen, and keyboard angles.

## Important APIs/Data Structures
`struct hinge_state` stores the IIO device, three HID report descriptors, callbacks, common HID attributes, labels, scan buffer, scale/offset values, and timestamp. `hinge_channels[]` defines three indexed `IIO_ANGL` channels plus timestamp, and `hinge_labels[]` maps channels to label strings.

## Control Flow
Probe parses common HID attributes, duplicates channels, parses all three custom-value report fields, adjusts scan realbits, installs a trigger, registers HID callbacks, then registers the IIO device. Raw reads synchronously fetch a selected custom HID value while powered. Callback capture fills scan slots; event callback pushes scan data with HID or fallback timestamp.

## Dependencies
Depends on HID sensor hub, HID sensor trigger/common helpers, IIO core, and IIO buffer support.

## Integration Points
Binds platform ID `"HID-SENSOR-INT-020b"` and uses `hsdev->usage` for report access. Exposes IIO labels `"hinge"`, `"screen"`, and `"keyboard"`.

## Risks
The driver assumes three custom values are present and ordered contiguously from custom value 1. Raw-data casts to `u32`/`int64_t` rely on HID report sizes and alignment. Callback registration happens before IIO registration, so error cleanup order matters.

## Test/Build Signals
Build requires HID IIO common support. Runtime tests should verify labels, raw reads, scale/offset/sample-frequency/hysteresis attributes, trigger setup, callback cleanup, and buffered timestamped samples.
