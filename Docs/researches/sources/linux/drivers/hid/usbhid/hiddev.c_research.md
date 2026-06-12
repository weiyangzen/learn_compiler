# Research: sources/linux/drivers/hid/usbhid/hiddev.c

## Purpose
`hiddev.c` implements the legacy USB HID character-device interface that exposes raw-ish HID report events and report/usage ioctls to userspace through `/dev/usb/hiddev*`. It bridges HID core events to per-open ring buffers and provides a userspace ABI for report discovery, report get/set operations, usage access, string retrieval, and device metadata.

## Important APIs/data structures
- `struct hiddev_list` represents one open file handle. It owns a fixed `HIDDEV_BUFFER_SIZE` ring of `struct hiddev_usage_ref`, head/tail indices, per-file flags, async notification state, a back pointer to `struct hiddev`, a list node, and a per-reader mutex.
- Exported event hooks are `hiddev_hid_event` and `hiddev_report_event`, called by HID core paths to enqueue usage-level or report-level events.
- File operations are `hiddev_open`, `hiddev_release`, `hiddev_read`, `hiddev_poll`, `hiddev_ioctl`, `hiddev_fasync`, a rejecting `hiddev_write`, and `noop_llseek`.
- Connection lifecycle is provided by `hiddev_connect(struct hid_device *hid, unsigned int force)` and `hiddev_disconnect(struct hid_device *hid)`.
- Helper lookup APIs include `hiddev_lookup_report`, `hiddev_lookup_usage`, `hiddev_ioctl_usage`, and `hiddev_ioctl_string`.

## Control flow
- `hiddev_connect` filters input-only application collections unless forced, allocates `struct hiddev`, initializes wait queues/list locks/mutexes, registers a USB minor with `usb_register_dev`, records the minor, and marks report initialization state from `HID_QUIRK_NO_INIT_REPORTS`.
- `hiddev_open` resolves the USB interface from the inode minor through `usbhid_find_interface`, checks the device existence lock, powers the HID device to full-on, opens HID hardware on first open, allocates a `hiddev_list`, and links it into the listener list.
- HID events call `hiddev_send_event`, which pushes each event into every open listener's ring if it is a usage event or the listener requested report events, sends `SIGIO`, and wakes blocking readers.
- `hiddev_read` chooses ABI record size based on `HIDDEV_FLAG_UREF`, waits for buffered data unless nonblocking or disconnected, copies compatible records to userspace, and advances the ring tail.
- `hiddev_ioctl` holds `existancelock`, rejects operations after disconnect, and handles version, application, device info, flags, string, report get/set/init, report/field/collection info, usage get/set, multi-usage access, and variable-length name/phys queries.
- `hiddev_disconnect` deregisters the USB minor, marks `exist = 0`, closes hardware and wakes readers if files remain open, or frees the hiddev object immediately when unopened. Final free for open devices happens in `hiddev_release`.

## Dependencies
- Uses HID core data structures and helpers for reports, fields, collections, `hid_hw_open/close/power/request/wait`, and `hid_to_usb_dev`.
- Depends on `usbhid.h` for `usbhid_init_reports`, `usbhid_find_interface`, `struct usbhid_device`, and the USB conversion macro.
- Depends on USB core for minor registration/deregistration and USB string/device metadata.
- Uses Linux character-device, poll, fasync, compat ioctl, wait queue, mutex, spinlock, vmalloc, and user-copy APIs.

## Integration points
- Connected from the USB HID driver when a HID interface should expose the legacy hiddev node.
- Userspace consumes the ABI through `/dev/usb/hiddev*` and `linux/hiddev.h` ioctls.
- HID core reports events into `hiddev_hid_event` and `hiddev_report_event`.
- The char device minor range changes with `CONFIG_USB_DYNAMIC_MINORS`, affecting node numbering.

## Risks
- `hiddev` is a legacy ABI; behavior changes to event filtering, ioctl return values, or structure copy sizes can break existing userspace.
- The per-open ring buffer overwrites old events when full by advancing `head` without explicit overflow reporting.
- Disconnect/open/read synchronization depends on `existancelock`, `list_lock`, wait queues, and per-reader mutexes; lifetime mistakes can become use-after-free or stuck-reader bugs.
- Ioctl index validation is security sensitive. The code uses bounds checks plus `array_index_nospec` for field, usage, and collection indexes, but any new ioctl path must preserve that pattern.
- `HIDIOCINITREPORT` and lazy initialization can trigger device I/O from ioctl context; devices with slow or faulty control endpoints can affect user-visible latency.

## Test/build signals
- Build coverage requires USB HID, hiddev support, and compatibility ioctl compilation when enabled.
- Runtime smoke tests should verify node creation/removal, blocking and nonblocking reads, poll readiness, fasync `SIGIO`, report-event mode, and `HIDDEV_FLAG_UREF` record format.
- ABI tests should exercise `HIDIOCGVERSION`, `HIDIOCGDEVINFO`, `HIDIOCGREPORTINFO`, `HIDIOCGFIELDINFO`, usage get/set/multi-usage ioctls, string/name/phys queries, and disconnect while descriptors are open.
- Security-oriented tests should pass invalid report types, report ids, field indexes, usage indexes, and multi-usage counts to confirm `-EINVAL`/`-EFAULT` handling.
