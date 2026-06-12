# Research: sources/linux/drivers/hid/hid-debug.c

## Purpose
This file implements the HID debugging support used by the kernel HID core. It resolves HID usages and input event codes to readable names, dumps parsed HID report descriptors and fields through debugfs, and streams live HID debug events through a per-open FIFO-backed `events` file.

## Important APIs/Data Structures
- `hid_usage_table[]` maps HID usage pages and usages to readable descriptions. It is the large static catalog used by usage resolution and report dumping.
- Event-name tables such as `events[]`, `keys[]`, `relatives[]`, `absolutes[]`, `leds[]`, `software[]`, `force[]`, and `names[]` map Linux input event types and codes to readable strings.
- `hid_debug_root` is the debugfs root dentry for `/sys/kernel/debug/hid`.
- `struct hid_debug_list` is allocated per opened `events` file and stores the target HID device, a kfifo, list node, and read mutex.
- Exported helpers include `hid_resolv_usage()`, `hid_dump_field()`, `hid_dump_device()`, `hid_debug_event()`, `hid_dump_report()`, and `hid_dump_input()`.
- Debugfs operations are centered on `hid_debug_rdesc_show()` and `hid_debug_events_fops`.

## Control Flow
Usage resolution starts in `hid_resolv_usage()`, which first resolves the usage page with `resolv_usage_page()`, then searches the usage table for a matching usage. When no `seq_file` is provided it allocates a temporary string buffer for event streaming; otherwise it writes directly to the sequence file.

Descriptor dumping flows through `hid_debug_rdesc_show()`: it prints the raw report descriptor bytes, takes `driver_input_lock`, calls `hid_dump_device()` to enumerate report types, reports, fields, usages, logical/physical ranges, units, sizes, counts, offsets, and flags, then prints HID-to-input mappings via `hid_dump_input_mapping()`.

Live event streaming begins when userspace opens a device's debugfs `events` file. `hid_debug_events_open()` allocates a `hid_debug_list`, allocates a FIFO, takes a device reference, and adds the list to `hdev->debug_list`. `hid_debug_event()` broadcasts strings into all open FIFOs under `debug_list_lock` and wakes `debug_wait`. `hid_debug_events_read()` blocks, returns `-EAGAIN` for nonblocking empty reads, returns `-EIO` after device debug teardown, and copies FIFO data to userspace. Poll reports readable data or hangup/error. Release removes the list, frees the FIFO, drops the device reference, and frees the allocation.

`hid_debug_register()` creates per-device debugfs directory entries `rdesc` and `events` and enables `hdev->debug`; `hid_debug_unregister()` disables debug, wakes blocked readers, and removes the files. `hid_debug_init()` and `hid_debug_exit()` create and remove the HID debugfs root.

## Dependencies
- Linux debugfs and seq_file for the static descriptor and mapping views.
- Linux kfifo, wait queues, mutexes, spinlocks, poll, user-copy helpers, and task signal state for event streaming.
- Linux HID core data structures such as `hid_device`, `hid_report_enum`, `hid_report`, `hid_field`, and `hid_usage`.
- Linux input event code definitions for event-name resolution.
- `linux/hid-debug.h` for exported debug constants and `struct hid_debug_list`.

## Integration Points
- Called by HID core setup and teardown through `hid_debug_init()`, `hid_debug_exit()`, `hid_debug_register()`, and `hid_debug_unregister()`.
- Other HID code can emit readable traces with `hid_debug_event()`, `hid_dump_report()`, and `hid_dump_input()`.
- The `rdesc` debugfs file exposes both raw descriptor bytes and parsed HID/input mappings for a single HID device.
- The `events` debugfs file is a live stream and supports blocking read and poll.
- Exports several helper symbols for other HID modules that need consistent dump formatting.

## Risks
- Event strings can be dropped if a per-open FIFO fills; `kfifo_in()` return value is not checked.
- `hid_debug_events_read()` has careful teardown race handling; changes around `hdev->debug`, wait queue removal, or device references could reintroduce use-after-free or stuck-reader behavior.
- Some table entries are hand-maintained and can lag new HID usage tables or Linux input codes.
- `hid_resolv_usage()` allocates with `GFP_ATOMIC` for non-`seq_file` callers, so callers must handle allocation failure.
- Descriptor dumping walks mutable report and input structures under `driver_input_lock`; missing that lock in future paths would risk inconsistent debug output.

## Test/Build Signals
- Build requires debugfs, seq_file, kfifo, poll, user access, HID core, HID debug headers, and current input event constants.
- Runtime validation should check that `/sys/kernel/debug/hid/<device>/rdesc` prints raw descriptor bytes, parsed fields, and mappings.
- `events` validation should cover blocking read, nonblocking read, poll readiness, multiple simultaneous readers, event broadcast, and teardown while readers are blocked.
- Symbol users should still link against exported dump helpers after changes to function signatures or headers.
