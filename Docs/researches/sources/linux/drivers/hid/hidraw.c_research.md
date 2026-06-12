# Research: sources/linux/drivers/hid/hidraw.c

## Purpose
This file implements the hidraw character-device interface, giving userspace unparsed access to raw HID reports. It manages hidraw minors, open file contexts, read queues, writes and report ioctls, poll/fasync notification, device connection, disconnection, and global class/char-device registration.

## Important APIs/Data Structures
- Global state includes `hidraw_major`, `hidraw_cdev`, `hidraw_class`, `hidraw_table[HIDRAW_MAX_DEVICES]`, and `minors_rwsem`.
- Per-open `struct hidraw_list` objects hold read buffers, head/tail indices, fasync state, read mutex, revocation state, and list linkage.
- File operations include `hidraw_read`, `hidraw_write`, `hidraw_poll`, `hidraw_open`, `hidraw_release`, `hidraw_ioctl`, `hidraw_fasync`, and `noop_llseek`.
- Exported HID-core hooks: `hidraw_report_event()`, `hidraw_connect()`, `hidraw_disconnect()`, `hidraw_init()`, and `hidraw_exit()`.
- Ioctl helpers split fixed-size metadata, read/write variable-size report transfers, and read-only string queries.

## Control Flow
`hidraw_init()` allocates a char-device range, registers the class, initializes the cdev, and exposes up to `HIDRAW_MAX_DEVICES` minors. `hidraw_connect()` allocates a hidraw device, reserves the first free minor under `minors_rwsem`, creates `/dev/hidrawN`, initializes wait/list state, and links it to the HID device. Opens allocate a per-file list, power and open the HID device on the first open, add the list to the device, and store it in `file->private_data`.

Reads block until the per-open ring has data, the device disappears, a signal arrives, or nonblocking mode returns `-EAGAIN`. Incoming reports from HID call `hidraw_report_event()`, which copies the report into each non-revoked reader's ring, triggers fasync `SIGIO`, and wakes waiters. Writes and set-report ioctls send output, feature, or input reports via interrupt output where possible or raw SET_REPORT fallback. Get-report ioctls issue raw GET_REPORT and copy results back. Release removes the reader, frees queued buffers, and drops the open reference; disconnect destroys the device node, wakes readers, and frees state after the last close.

## Dependencies
- Uses Linux fs, cdev, device class, poll, waitqueue, mutex, rwsem, spinlock, fasync, uaccess, and HID raw request/output APIs.
- Includes the hidraw UAPI header for ioctl numbers and report descriptor structures.
- Depends on HID low-level drivers implementing `raw_request` or output-report paths for report transfers.

## Integration Points
- Called by HID core connect/disconnect paths when devices expose hidraw.
- Exposes `/dev/hidraw*` nodes and UAPI ioctls such as descriptor size/descriptor/raw info/name/phys/uniq/feature/input/output report operations.
- Feeds raw input reports to all open file handles independently, preserving per-reader queues.

## Risks
- Lifetime is split across global minor table, HID device existence, open reference count, and per-open list nodes; mistakes can produce use-after-free or leaked minors.
- Per-reader buffers can overflow; full readers silently skip new reports for that open file.
- Variable-size ioctl lengths are taken from encoded ioctl size and require the first report-number byte; too-short or too-large buffers are rejected.
- `HIDIOCREVOKE` only marks the calling list revoked, so revocation semantics are per-open rather than per-device.

## Test/Build Signals
- Build signal: the file must compile into the HID core with exported GPL symbols consumed by HID device setup.
- Runtime signal: hidraw initialization should log the raw HID driver message and create `/dev/hidrawN` nodes as HID devices connect.
- Behavioral signal: `read()` should return raw report bytes, `poll()` should reflect readable/hangup states, `HIDIOCGRDESC` should return the parsed descriptor, and report ioctls should map to low-level HID requests.
