# Research: sources/linux/include/linux/hid.h

## Purpose
This is the central in-kernel HID core header. It defines HID descriptor parsing constants, report data structures, device and driver abstractions, low-level transport callbacks, matching helpers, input mapping helpers, and HID core APIs.

## Important APIs/Data Structures
Important structures include `hid_item`, parser state (`hid_global`, `hid_local`, `hid_parser`), report model (`hid_usage`, `hid_field`, `hid_report`, `hid_report_enum`), `hid_battery`, `hid_device`, `hid_driver`, and `hid_ll_driver`. APIs include device allocation/add/destroy, driver registration, parsing, connection, input report handling, report requests, raw requests, output reports, quirks, and power/open/close helpers.

## Control Flow
A low-level transport allocates a `hid_device`, sets `ll_driver`, parses the report descriptor, matches a `hid_driver`, connects input/hidraw/hiddev/FF paths, and routes incoming reports through raw/event/report callbacks. Helpers guard probe/remove input delivery with `hid_device_io_start/stop`.

## Dependencies
It includes core kernel device, input, workqueue, mutex, power-supply, uapi HID, and HID-BPF headers.

## Integration Points
This header is shared by USB, Bluetooth, I2C, SPI, hidraw, hiddev, HID-BPF, sensor, and device-specific HID drivers.

## Risks
The structures are central and configuration-sensitive; changing fields, callback semantics, report length calculations, or quirks can regress many transports. Input mapping must validate event code ranges and descriptor parsing must tolerate malformed devices.

## Test/Build Signals
Build broad HID configurations including hidraw, hiddev, HID-BPF, battery, and transports. Runtime coverage should include descriptor parsing, input reports, feature/output reports, driver matching, suspend/resume, quirks, and hot unplug.
