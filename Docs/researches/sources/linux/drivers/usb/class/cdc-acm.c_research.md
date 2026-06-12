# Research: sources/linux/drivers/usb/class/cdc-acm.c

## Purpose
This file implements the USB CDC ACM class driver, exposing USB modems, AT-command ports, and similar ACM devices as Linux TTY devices named `ttyACM*`.

## Important APIs/Data Structures
- `struct usb_driver acm_driver` binds matching CDC ACM USB interfaces and handles disconnect, PM, reset, and ID matching.
- `struct tty_driver *acm_tty_driver` and `tty_operations acm_ops` expose the serial TTY API.
- `struct acm` from `cdc-acm.h` stores USB interfaces, URBs, coherent buffers, TTY port state, line coding, modem-control state, wait queues, locks, quirks, and PM state.
- `struct acm_wb` and `struct acm_rb` manage write and read URB buffers.
- `acm_ids[]` contains standard CDC ACM matches plus many device-specific quirks and ignore rules.
- Sysfs attributes expose ACM capabilities and optional country-code descriptors.
- Control helpers send `SET_CONTROL_LINE_STATE`, `SET_LINE_CODING`, and `SEND_BREAK`.

## Control Flow
Module init allocates and registers a dynamic real-raw TTY driver, then registers the USB driver. Probe parses CDC descriptors, handles quirked devices without valid union descriptors, identifies control/data interfaces and endpoints, allocates a minor, initializes `tty_port`, allocates coherent control/read/write buffers and URBs, creates sysfs files, claims the data interface if separate, applies initial line coding, clears halts for selected quirks, and registers `ttyACM<minor>`.

TTY open enters through `acm_tty_open()` and the tty-port activation path. `acm_port_activate()` enables remote wakeup, submits the control interrupt URB unless a quirk keeps it permanently active, applies termios line coding, clears throttling, and submits read URBs. Writes allocate an ACM write buffer, copy data from the TTY layer, acquire an async PM reference, queue immediately or anchor while suspended, and complete in `acm_write_bulk()`. Reads complete in `acm_read_bulk_callback()`, push received bytes to the tty flip buffer, and resubmit unless throttled or in error recovery.

Control notifications arrive in `acm_ctrl_irq()`. The handler reassembles fragmented CDC notifications, updates carrier/modem status in `acm_process_notification()`, pushes break events, wakes ioctl waiters, and resubmits the control URB. Deferred work handles write wakeups, RX stalls, and delayed recovery after overflow/protocol errors.

Disconnect marks the device disconnected, poisons URBs to stop resubmission, removes sysfs files and interface data, vhangups the TTY, cancels delayed work, unregisters the TTY device, frees URBs and buffers, releases a claimed sibling interface, and drops the tty-port reference. Suspend poisons URBs and refuses autosuspend while transmitting; resume unpoisons, restarts control/read URBs, and drains delayed writes.

## Dependencies
- Linux USB core, CDC descriptor parser, TTY core, tty port helpers, line discipline hooks, IDR minor allocation, mutex/spinlock/waitqueue primitives, workqueues, and runtime PM.
- `cdc-acm.h` supplies the private structures and quirk bits.
- Optional build interactions in the ID table avoid claiming devices better served by other configured drivers.

## Integration Points
- Provides `/dev/ttyACM*` devices through the TTY subsystem.
- Claims separate CDC data interfaces on behalf of the same ACM instance.
- Uses USB autosuspend and remote-wakeup flags so open TTYs keep the device usable while allowing idle PM.
- Exposes capability and country-code information through USB interface sysfs attributes.
- Cooperates with generic CDC descriptors while carrying a large quirk table for broken or vendor-specific devices.

## Risks
- Probe must correctly handle malformed descriptors, collapsed control/data interfaces, switched endpoints, and quirked vendor-class data interfaces.
- URB resubmission, suspend, disconnect, and delayed work share state; poisoning order is important to prevent resubmission after unplug.
- Modem-control state has noted incomplete locking around `ctrlout`.
- Fragmented notification reassembly allocates with `GFP_ATOMIC`; allocation failure drops the partial message.
- Autosuspend races can affect delayed writes and control polling quirks.
- The ID table intentionally ignores some devices, so match ordering and conditional exclusions matter.

## Test/Build Signals
- Build coverage requires `CONFIG_USB_ACM` with `CONFIG_TTY`.
- Runtime signals include successful creation/removal of `ttyACM*`, open/close, termios changes, DTR/RTS, break control, carrier-change ioctls, fragmented serial-state notifications, RX throttle/unthrottle, suspend/resume, reset-resume, and unplug while open.
- Descriptor coverage should include normal union descriptors, no-union quirks, collapsed interfaces, switched endpoints, interrupt-vs-bulk data endpoints, and devices requiring zero packets or persistent control polling.
