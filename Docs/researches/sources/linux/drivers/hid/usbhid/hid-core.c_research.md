# Research: sources/linux/drivers/hid/usbhid/hid-core.c

## Purpose
`usbhid/hid-core.c` is the generic USB HID transport driver. It probes USB HID interfaces, fetches and parses HID descriptors, allocates URBs and DMA buffers, handles interrupt/control I/O, integrates USB power management and reset recovery, and exposes HID low-level callbacks to the HID core.

## Important APIs/Data Structures
The file defines module parameters for mouse, joystick, and keyboard polling intervals, LED autosuspend behavior, and boot quirks. The central runtime object is `struct usbhid_device` from `usbhid.h`, referenced through `hid->driver_data`. `usb_hid_driver` implements HID low-level callbacks: parse, start, stop, open, close, power, request, wait, raw_request, output_report, idle, and may_wakeup. The `hid_driver` USB driver binds to interfaces with HID class.

## Control Flow
Probe requires an interrupt IN endpoint, allocates a HID device and `usbhid_device`, fills identity strings and USB metadata, initializes locks/work/timer, then calls `hid_add_device()`. Parse reads the HID descriptor from interface or endpoint extra descriptors, applies quirks, retrieves the report descriptor over control pipe, and calls `hid_parse_report()`. Start sizes buffers from parsed reports, allocates coherent buffers and URBs, discovers interrupt endpoints, creates control URB, starts always-poll devices, and initializes keyboard LEDs/wakeup. Open enables input polling and remote wakeup, starts the IN URB, and delays briefly to drain stale events. URB completions feed input reports, advance output/control queues, and trigger retry/reset logic on errors. Stop/disconnect kill URBs, cancel delayed work, free buffers, and mark disconnected.

## Dependencies
The file depends on USB core APIs, HID core APIs, HID quirks/debug/raw/hiddev hooks, input helpers, workqueues, timers, wait queues, spinlocks, mutexes, and optional PID force feedback and HIDDEV support.

## Integration Points
It registers as USB driver `usbhid` and as the HID low-level transport for USB devices. Optional integrations include HIDDEV callbacks under `CONFIG_USB_HIDDEV` and force feedback initialization through `hid_pidff_init`. `usbhid_find_interface()` exposes USB interface lookup by minor.

## Risks
I/O state is coordinated through bit flags, spinlocks, mutexes, timers, and URB callbacks; races around suspend, reset, disconnect, and queue draining are the main risk. Queue full or timed-out control/output requests are dropped or unlinked. Autosuspend is blocked for pressed keys and optionally LEDs, which affects power behavior. Descriptor repair for malformed optional descriptor counts is intentionally permissive but could mask firmware issues.

## Test/Build Signals
Build should cover base `USB_HID`, optional `USB_HIDDEV`, optional `HID_PID`, and PM-enabled configurations. Runtime signals include descriptor fetch/parse failures, missing interrupt endpoint, URB submission errors, input report delivery, output/control queue progress, suspend/autosuspend decisions, reset descriptor comparison, quirk parsing, LED initialization, and disconnect cleanup without use-after-free.
