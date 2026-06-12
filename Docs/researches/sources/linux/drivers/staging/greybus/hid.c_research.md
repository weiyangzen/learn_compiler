# Research: sources/linux/drivers/staging/greybus/hid.c

## Purpose
`hid.c` bridges a Greybus HID bundle to the Linux HID subsystem. It retrieves HID descriptors over Greybus, creates a `hid_device`, implements low-level HID callbacks, forwards raw reports, and injects unsolicited input reports.

## Important APIs/Data Structures
- `struct gb_hid` owns the bundle, connection, `hid_device`, Greybus HID descriptor, state flags, and input buffer.
- Greybus helpers implement get descriptor, get report descriptor, power on/off, get report, and set report.
- `gb_hid_ll_driver` supplies HID callbacks: parse, start, stop, open, close, power, and raw_request.
- `gb_hid_request_handler()` receives `GB_HID_TYPE_IRQ_EVENT` reports.

## Control Flow
Probe requires exactly one HID CPort, allocates `gb_hid`, creates/enables the Greybus connection, allocates a HID device, initializes it from the Greybus descriptor, and calls `hid_add_device()`. HID parse fetches and parses the report descriptor. Start computes a max report buffer and optionally initializes input/feature reports. Open powers the remote HID on and sets `GB_HID_STARTED`; close clears it and powers off. Raw requests map HID get/set report calls to Greybus operations. Incoming IRQ events are passed to `hid_input_report()` only while started.

## Dependencies
- Linux HID core, bitops, mutex/slab, Greybus operations, and runtime PM.
- Greybus HID protocol structures from `<linux/greybus.h>`.

## Integration Points
- Registers as Greybus driver `hid` for `GREYBUS_CLASS_HID`.
- Parent device for HID is the Greybus bundle device.
- Runtime PM is taken around report descriptor, report, and power operations.

## Risks
- `gb_hid_request_handler()` does not validate payload size before treating it as an input report structure; it relies on Greybus message sizing and HID parser tolerance.
- `__gb_hid_output_raw_report()` calculates transfer result but returns `0`, which may hide byte-count semantics from callers.
- A Greybus bus type is commented out, so HID bus identification is incomplete in this file.
- Descriptor length must be nonzero and within `HID_MAX_DESCRIPTOR_SIZE`.

## Test/Build Signals
- Build requires HID core and Greybus HID protocol definitions.
- Runtime tests should cover descriptor fetch/parse, power transitions on open/close, raw get/set report paths, unsolicited input reports before/after open, and disconnect cleanup.
