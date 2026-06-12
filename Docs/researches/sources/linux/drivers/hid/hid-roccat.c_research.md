# Research: sources/linux/drivers/hid/hid-roccat.c

## Purpose

`hid-roccat.c` implements the shared Roccat character-device helper used by Roccat HID drivers to deliver vendor-specific events to user space. It is not itself a device-specific HID driver; it allocates `/dev/roccat...` minors, buffers fixed-size special reports, and exports connection/event APIs for other Roccat modules.

## Important APIs/Data Structures

- `struct roccat_device` tracks one minor, the attached `struct hid_device`, the report size, open/exist state, wait queue, reader list, and a single circular report buffer.
- `struct roccat_reader` is per-open file state with an independent read pointer into the shared circular buffer.
- `struct roccat_report` owns a dynamically allocated report payload.
- `roccat_connect()` creates a device node for a HID device and returns the minor.
- `roccat_disconnect()` removes the device node and handles delayed free if readers are still open.
- `roccat_report_event()` is exported for device drivers to push one report into the ring from interrupt context.
- `ROCCATIOCGREPSIZE` is the ioctl exposed through `roccat_ioctl()` to query fixed report size.

## Control Flow

Module init allocates a character-device range and registers `roccat_ops`. Device-specific Roccat drivers call `roccat_connect()` after they have a HID device and class; this reserves an entry in `devices[]`, creates a device node, initializes locks and wait queues, and records the report size. User-space open allocates a reader, powers and opens the HID hardware when the first reader arrives, and starts reading only new reports. `roccat_report_event()` duplicates incoming report bytes, replaces the oldest ring slot, advances slow readers if the ring wrapped, and wakes waiters. Read blocks or returns `-EAGAIN` until data, signal, or disconnect; poll reports readable data or hangup/error on removal. Release removes the reader and powers/closes the HID device on the last close. Disconnect marks the device absent, removes the node, wakes blocked readers, and either frees immediately or after the final close.

## Dependencies

The file depends on Linux character device, poll, wait queue, mutex, user-copy, and HID core APIs. It includes `<linux/hid-roccat.h>` for exported API declarations and ioctl values. Runtime integration depends on callers providing a device class and invoking the exported helper functions from their own HID probe/remove/raw-event paths.

## Integration Points

This module bridges HID drivers and user-space Roccat tooling. Other Roccat HID drivers use `roccat_connect()` and `roccat_disconnect()` for lifecycle, and use `roccat_report_event()` to emit device-specific macro/profile/DPI events that are not represented as regular input events or convenient hidraw records. User space consumes the generated character device with `read`, `poll`, and `ROCCATIOCGREPSIZE`.

## Risks

The global `devices[]` array is capped at eight minors, so excess devices fail to connect. `roccat_report_event()` indexes `devices[minor]` without taking `devices_lock`, relying on callers not racing disconnect in unsafe ways. Reports larger than the user read buffer are intentionally truncated and the remainder is discarded. The shared ring has one writer and multiple readers; slow readers lose old events on wrap. Disconnect/free behavior depends on `open` and `exist` state staying consistent across HID removal and file release.

## Test/Build Signals

Build signals are successful compilation as a module exporting `roccat_report_event`, `roccat_connect`, and `roccat_disconnect`, plus registration of the `roccat` cdev major. Functional signals include creating a Roccat device node, `ROCCATIOCGREPSIZE` returning the configured size, blocking and nonblocking reads behaving correctly, poll wakeups on new reports, slow-reader wrap behavior, and blocked readers receiving `-EIO` or hangup after disconnect.
