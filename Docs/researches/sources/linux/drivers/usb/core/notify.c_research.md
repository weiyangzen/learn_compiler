# Research: sources/linux/drivers/usb/core/notify.c

## Purpose
`notify.c` provides usbcore's blocking notifier chain for USB topology events. It lets other kernel code register callbacks for USB device and bus add/remove notifications.

## Important APIs/Data Structures
- `BLOCKING_NOTIFIER_HEAD(usb_notifier_list)` stores registered notifier blocks.
- `usb_register_notify()` and `usb_unregister_notify()` are exported GPL APIs for registering and unregistering `struct notifier_block` callbacks.
- `usb_notify_add_device()`, `usb_notify_remove_device()`, `usb_notify_add_bus()`, and `usb_notify_remove_bus()` dispatch internal events with `USB_DEVICE_ADD`, `USB_DEVICE_REMOVE`, `USB_BUS_ADD`, and `USB_BUS_REMOVE`.

## Control Flow
External clients register a notifier block. When usbcore adds or removes a `struct usb_device` or `struct usb_bus`, the matching `usb_notify_*()` function calls `blocking_notifier_call_chain()` with the event code and object pointer.

## Dependencies
- Kernel notifier infrastructure from `linux/notifier.h`.
- USB object definitions and event constants from `linux/usb.h` and internal `"usb.h"`.
- Blocking notifier semantics mean callbacks run in process context and may sleep, subject to caller context.

## Integration Points
- Called by USB bus/device lifecycle code outside this file.
- Consumed by kernel modules that need global USB topology changes without binding as USB drivers.
- Event payload type depends on the event code: device events pass `struct usb_device *`, bus events pass `struct usb_bus *`.

## Risks
- Callbacks run synchronously in the notification path; slow or blocking callbacks can delay USB lifecycle progress.
- Consumers must unregister before their storage disappears or callbacks may call stale function pointers.
- The untyped `void *` notifier payload requires event-code-aware casting.

## Test/Build Signals
- Build coverage comes with usbcore.
- Runtime validation can register a notifier module and verify add/remove events during device plug/unplug and host-controller registration/removal.
