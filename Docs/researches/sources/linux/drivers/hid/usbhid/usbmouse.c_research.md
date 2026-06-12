# Research: sources/linux/drivers/hid/usbhid/usbmouse.c

## Purpose
`usbmouse.c` implements the simple USB HID Boot Protocol mouse driver. It binds boot-protocol mouse interfaces, registers a Linux input device, reads small interrupt-in reports, and translates the fixed boot mouse packet into button, relative motion, and wheel events.

## Important APIs/data structures
- `struct usb_mouse` stores name/physical path strings, USB device, input device, interrupt URB, coherent report buffer, and DMA address.
- `usb_mouse_irq` is the interrupt URB completion handler.
- `usb_mouse_open` and `usb_mouse_close` submit and kill the interrupt URB for input-device open/close.
- `usb_mouse_probe` and `usb_mouse_disconnect` are the USB driver lifecycle callbacks.
- The module binds `USB_INTERFACE_INFO(USB_INTERFACE_CLASS_HID, USB_INTERFACE_SUBCLASS_BOOT, USB_INTERFACE_PROTOCOL_MOUSE)`.

## Control flow
- Probe accepts interfaces with exactly one interrupt-in endpoint, allocates `struct usb_mouse`, an input device, an 8-byte coherent report buffer, and one interrupt URB.
- It builds a device name from USB strings or a VID/PID fallback, assigns the physical path, fills input ids, enables EV_KEY and EV_REL, advertises left/right/middle/side/extra buttons plus X/Y/wheel relative axes, fills the interrupt URB, registers the input device, and stores interface data.
- Opening the input device submits the interrupt URB. Closing kills it.
- On successful URB completion, `usb_mouse_irq` reads button bits from byte 0, relative X/Y from bytes 1/2, wheel from byte 3, reports them through input core, syncs, and resubmits the URB.
- URB unlink/shutdown statuses stop processing and return; other errors skip event reporting but still attempt resubmission.
- Disconnect clears interface data, kills the URB, unregisters the input device, frees the URB and coherent buffer, and releases the state object.

## Dependencies
- Depends on USB core, USB input helpers, HID constants, coherent DMA allocation, URBs, and Linux input APIs.
- Includes `hid-ids.h` only when building as a USB HID module for Apple ID availability, but this file's match table itself uses generic boot mouse matching.

## Integration points
- Provides a lightweight alternative path for HID boot mouse interfaces, exposing only standard relative mouse input through evdev.
- The input subsystem owns open/close demand, so USB polling starts only when an input client opens the device.
- USB core owns bind/unbind through `module_usb_driver`.

## Risks
- The driver assumes the boot-protocol packet layout and only consumes the first four bytes. Devices needing descriptor-driven parsing, extra buttons beyond five, horizontal wheel, high-resolution wheel, or absolute coordinates need the full HID stack instead.
- Interrupt URB resubmission failures leave the device silent until reopen/replug.
- The code reports `REL_WHEEL` from `data[3]` even if the endpoint max packet is shorter than four bytes; the coherent buffer is 8 bytes, but malformed short reports may reuse stale bytes unless USB/HID guarantees full boot reports.
- Probe failure cleanup must handle partially allocated state; changes to allocation order need matching cleanup labels.

## Test/build signals
- Build coverage requires USB, HID, and input support for the `usbmouse` module.
- Runtime tests should verify probe on a boot mouse, input open/close, left/right/middle/side/extra buttons, X/Y relative movement, wheel events, and clean disconnect.
- Negative tests should cover wrong endpoint count/type, interrupt URB errors, short reports, and rapid unplug during active polling.
