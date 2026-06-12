# Research: sources/linux/drivers/hid/hid-logitech-dj.c

## Purpose

`hid-logitech-dj.c` implements the receiver-side HID driver for Logitech DJ, Unifying, Lightspeed, 27 MHz, Bluetooth-proxy, and Dinovo receiver families. A receiver exposes one or more physical HID interfaces, but paired peripherals should appear as separate logical HID devices. This driver binds the receiver interfaces, switches them into DJ/HID++ notification mode, discovers paired devices, creates child `hid_device` instances, synthesizes descriptors for those child devices, and routes incoming reports to the correct child.

The file also handles receiver-specific differences: DJ report mode, HID++ receiver notifications, unnumbered keyboard or mouse reports, 27 MHz pairing behavior, Bluetooth receiver path matching, Lightspeed descriptor variants, LED forwarding, and special keyboard-with-touchpad forwarding.

## Important APIs and Data Structures

- `enum recvr_type` identifies receiver protocol variants such as `recvr_type_dj`, `recvr_type_hidpp`, `recvr_type_gaming_hidpp_ls_1_3`, `recvr_type_27mhz`, `recvr_type_bluetooth`, and `recvr_type_dinovo`.
- `struct dj_receiver_dev` is the shared receiver state across multiple HID interfaces. It stores interface pointers (`mouse`, `keyboard`, `hidpp`), child slots in `paired_dj_devices`, a global list node, `kref`, work item, notification `kfifo`, locking, mode flags, receiver type, and the last query time.
- `struct dj_device` is the per-child logical device wrapper. It links the child `hid_device` to its receiver, records the receiver slot index, and stores a bitmask of supported reports.
- `struct dj_report` and `struct hidpp_event` model receiver DJ reports and HID++ long-report notifications.
- `struct dj_workitem` is the deferred-work payload for pairing, unpairing, empty-list, and unknown-device recovery operations.
- Descriptor arrays such as `kbd_descriptor`, `mse_descriptor`, `mse_high_res_descriptor`, `consumer_descriptor`, `syscontrol_descriptor`, `media_descriptor`, and `hidpp_descriptor` are concatenated by `logi_dj_ll_parse()` to synthesize each child report descriptor.
- `logi_dj_ll_driver` is the custom low-level driver for child HID devices. Its `parse`, `raw_request`, and `may_wakeup` hooks make the child behave like an independent HID device while transport remains through the receiver.
- `logi_djreceiver_driver` is the module's `struct hid_driver`, with `.probe`, `.remove`, `.raw_event`, and `.reset_resume`.

## Control Flow

Probe starts in `logi_dj_probe()`. The driver parses the current interface, checks receiver type and interface count, ignores unrelated extra KVM interfaces, validates expected DJ report size, detects whether the interface carries the HID++ application, and obtains or creates a shared `dj_receiver_dev` with `dj_get_receiver_dev()`. It starts HID hardware with hidraw and hiddev only, switches the HID++ interface into DJ mode when available, opens the hardware, starts IO, marks the receiver ready, and queries currently paired devices.

Receiver sharing is managed by `dj_find_receiver_dev()`, `dj_get_receiver_dev()`, and `dj_put_receiver_dev()`. USB receivers compare interface paths using `/`, while Bluetooth-proxy receivers use `.` because their keyboard and mouse interfaces can be separate USB devices behind a hub. The shared object is reference counted and removed from the global list only when all associated interfaces are gone.

Pairing and unpairing are deferred. Raw-event handlers queue `dj_workitem` records into `notif_fifo` under `djrcv_dev->lock`, then schedule `delayedwork_callback()`. The worker checks `ready`, pops one item, reschedules itself if more are pending, and calls `logi_dj_recv_add_djhid_device()`, `logi_dj_recv_destroy_djhid_device()`, `logi_dj_recv_query_paired_devices()`, or no-op empty-list handling.

Child device creation in `logi_dj_recv_add_djhid_device()` allocates a `hid_device`, assigns `logi_dj_ll_driver`, derives product and name from notification metadata, sets `HID_GROUP_LOGITECH_DJ_DEVICE` or `HID_GROUP_LOGITECH_27MHZ_DEVICE`, appends the receiver slot to `phys`, records a `dj_device`, stores it in `paired_dj_devices`, and registers it with `hid_add_device()`. Failures unwind both the slot and allocated HID device.

`logi_dj_ll_parse()` builds a synthetic descriptor based on `reports_supported`. Keyboard, mouse, high-resolution mouse, Bluetooth mouse, 27 MHz mouse, keyboard touchpad, multimedia, power keys, media center, and HID++ report fragments are appended into one descriptor before `hid_parse_report()`. `logi_dj_ll_raw_request()` routes child HID++ requests through the receiver, rewrites the device index except for pairing-information special cases, forwards LED reports directly to keyboard interfaces for non-DJ receivers, or wraps LED requests in a DJ short report for DJ receivers.

Incoming receiver events enter `logi_dj_raw_event()`. Unnumbered keyboard and mouse packets are normalized by prepending or substituting report IDs. Numbered `REPORT_ID_DJ_SHORT` and `REPORT_ID_DJ_LONG` packets go through `logi_dj_dj_event()`. HID++ short and long packets go through `logi_dj_hidpp_event()`. Other input reports are routed with `logi_dj_recv_forward_input_report()`.

`logi_dj_dj_event()` validates receiver slot indexes, queues pairing notifications for unknown slots, handles unpair notifications, emits null reports on link-loss to release stuck keys, and otherwise forwards input to the child with `hid_input_report()`. `logi_dj_hidpp_event()` handles receiver-index pairing-information answers, 27 MHz replacement pairing, HID++ device-connected notifications, child report forwarding, and unknown-device recovery.

Removal in `logi_dj_remove()` marks the receiver not ready, cancels pending work, closes and stops the physical HID device, destroys all known child devices under locking, and drops the shared receiver reference. Reset resume re-enters DJ mode for the HID++ interface.

## Dependencies

The driver depends on HID core and low-level HID APIs: `hid_parse()`, `hid_hw_start()`, `hid_hw_open()`, `hid_device_io_start()`, `hid_input_report()`, `hid_allocate_device()`, `hid_add_device()`, `hid_destroy_device()`, `hid_hw_raw_request()`, `hid_hw_request()`, `hid_parse_report()`, and `hid_compare_device_paths()`.

It uses kernel infrastructure for object lifetime and concurrency: `kref`, `list_head`, global mutex `dj_hdev_list_lock`, per-receiver spinlock, workqueues, `kfifo`, jiffies rate limiting, and USB interface inspection through `hid_is_usb()` and `to_usb_interface()`.

Device IDs and product constants come from `hid-ids.h`. Report bit helpers use kernel macros such as `BIT`, `BIT_ULL`, `GENMASK`, and `get_unaligned_le32()`.

## Integration Points

This file is the parent-side companion to Logitech HID++ child handling. Child devices created here carry HID groups (`HID_GROUP_LOGITECH_DJ_DEVICE` or `HID_GROUP_LOGITECH_27MHZ_DEVICE`) that are matched by `hid-logitech-hidpp.c` and other HID drivers. HID++ reports are forwarded to the child but also returned to hid-core in some cases so hidraw on the receiver can still observe full traffic.

The synthesized child HID devices integrate with generic HID input, hidraw, hiddev, and power-management wakeup through `logi_dj_ll_driver`. User-space sees paired peripherals as independent devices with stable names and `phys` paths derived from the receiver.

Receiver ID matching is centralized in `logi_dj_receivers`, covering Unifying, Nano, Lightspeed, Powerplay, 27 MHz, MX Bluetooth-proxy, and Dinovo receivers. USB extra interfaces beyond the expected receiver count are deliberately handed back to generic HID.

## Risks

The driver is concurrency sensitive. Pairing events arrive in atomic raw-event context, but child device creation and destruction happen later in workqueue context. Incorrect locking around `paired_dj_devices` or `ready` can cause use-after-free, lost notifications, or reports routed to destroyed children.

The shared receiver object spans multiple HID interfaces. Path comparison differences between normal USB and Bluetooth-proxy devices are essential; a mismatch can split one receiver into multiple state objects or merge unrelated devices.

Unknown-device recovery is rate-limited and depends on querying paired devices after missed notifications. KVMs and probe-time packet drops are explicitly supported, so changes that assume complete notification delivery risk regressing real setups.

Report descriptor synthesis is fragile because child capabilities are inferred from receiver notifications and receiver type. Wrong `reports_supported` bits can expose missing input capabilities, duplicate reports, or unsupported HID++ channels.

Raw request rewriting has special cases for pairing-information and LED reports. Incorrect device-index rewriting could send HID++ commands to the receiver instead of the child, or vice versa.

27 MHz security handling warns when keyboard traffic is unencrypted and handles replacement devices without explicit unpair events. That code has user-visible security and pairing behavior.

## Test and Build Signals

This file builds as a HID module through `module_hid_driver(logi_djreceiver_driver)` and requires HID, USB HID, workqueue, kfifo, and Logitech ID definitions. Basic compile coverage should catch descriptor array type issues, low-level HID callback signature mismatches, and missing device IDs.

Runtime validation needs actual receiver hardware or HID replay. Important signals are successful probe across all physical receiver interfaces, creation and destruction of child HID devices after pair or unpair notifications, correct input routing for keyboard, mouse, consumer, power, media, LED, HID++, unnumbered mouse, and unnumbered keyboard reports, and no stuck keys after link-loss null-report forwarding.

Regression tests should include KVM-like missed pairing notifications, delayed HID++ interface enumeration, receiver reset/resume, 27 MHz replacement pairing, Lightspeed LED forwarding, Bluetooth/Dinovo path matching, and hidraw visibility for receiver HID++ traffic.
