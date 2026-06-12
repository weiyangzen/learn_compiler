# Research: sources/linux/drivers/hid/hid-core.c

## Purpose

`hid-core.c` is the central Linux HID bus and report-processing implementation. It parses HID report descriptors, owns `struct hid_device` lifecycle, connects devices to hid-input, hidraw, hiddev, and special drivers, dispatches input reports, sends output/feature reports through lower-level transports, supports BPF descriptor and event hooks, and registers the `hid` bus.

## Important APIs/Data Structures

- Report parsing builds `struct hid_report`, `struct hid_field`, `struct hid_usage`, and `struct hid_collection` data from descriptor items.
- Exported parser and report helpers include `hid_parse_report`, `hid_open_report`, `hid_validate_values`, `hid_setup_resolution_multiplier`, `hid_output_report`, `hid_alloc_report_buf`, `hid_set_field`, and `hid_find_field`.
- Report I/O helpers include `hid_input_report`, `hid_safe_input_report`, `hid_report_raw_event`, `hid_hw_request`, `hid_hw_raw_request`, and `hid_hw_output_report`.
- Device/driver APIs include `hid_allocate_device`, `hid_add_device`, `hid_destroy_device`, `hid_connect`, `hid_disconnect`, `__hid_register_driver`, `hid_unregister_driver`, `hid_match_id`, and `hid_match_device`.
- `hid_bus_type` defines the bus name, attribute groups, match/probe/remove hooks, and uevent generation.

## Control Flow

Lower-level transports allocate a HID device, parse and store the raw report descriptor, then call `hid_add_device()`. The core applies quirks, rejects ignored devices, scans descriptors to classify the device group, assigns a bus name, registers debugfs, and adds the device to the HID bus. Driver probe first applies any HID-BPF descriptor fixup, checks dynamic and static IDs, resets quirks, assigns the driver, and either calls the driver's probe or opens reports and starts hardware by default. `hid_open_report()` optionally runs a driver's descriptor fixup, parses collections and fields, and sets parsed state. `hid_hw_start()` starts the lower-level driver and connects requested listeners. Incoming reports pass through `__hid_input_report()`, BPF dispatch, optional driver `raw_event`, raw/hiddev reporting, field extraction, event callbacks, hid-input delivery, and report completion callbacks.

## Dependencies

The file depends on Linux core device and bus infrastructure, HID public headers, hid-input, hidraw, hiddev, hid-debug, HID quirks, HID BPF hooks, memory allocation, semaphores, mutexes, waitqueues, spinlocks, unaligned little-endian access, and module init/exit infrastructure. It also depends on each lower-level HID transport supplying required operations such as `parse`, `start`, `stop`, `raw_request`, and optionally `open`, `close`, `request`, and `output_report`.

## Integration Points

`hid-core.c` is the integration layer for all HID drivers in this group. Special drivers call `hid_parse`, `hid_hw_start`, `hid_hw_stop`, `hid_hw_open`, `hid_hw_close`, `hid_set_field`, and report request helpers provided here. The core exposes sysfs attributes such as `modalias`, `country`, and binary `report_descriptor`, emits HID uevents, handles dynamic `new_id`, and coordinates reprobe when special driver matching changes.

## Risks

Descriptor parsing is security-sensitive: it must guard report size, field counts, usage counts, invalid IDs, invalid ranges, collection stack underflow/overflow, and truncated items. Report handling must validate buffer sizes before field extraction and keep driver input locked to avoid concurrent remove/probe races. `hid_compare_device_paths()` assumes `strrchr()` finds the separator; callers need meaningful physical paths. The BPF descriptor path can force rescans and reclassification, so cleanup of old descriptors and parsed state is critical. Listener connection logic must avoid devices with no consumers unless the driver intentionally handles raw events.

## Test/Build Signals

The module registers `hid_bus_type` from `hid_init()`, initializes hidraw and debug support, and exports many GPL symbols used by special HID drivers. Build validation should cover HID core with and without `CONFIG_HID_BPF`, hidraw, hiddev, and PM. Runtime signals include successful bus registration, descriptor sysfs reads, modalias uevents, special-driver matching, dynamic `new_id`, safe handling of malformed descriptors, hidraw/input/hiddev listener creation, report input dispatch, output and feature report requests, suspend/resume forwarding, and clean driver/device removal.
