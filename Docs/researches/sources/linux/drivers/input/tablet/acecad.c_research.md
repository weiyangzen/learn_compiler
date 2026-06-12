# Research: sources/linux/drivers/input/tablet/acecad.c

## Purpose
This file implements a USB input driver for Acecad Flair and Acecad 302 tablets. It parses interrupt reports and publishes pen position, pressure, proximity, touch, and stylus button events.

## Important APIs/Data Structures
`struct usb_acecad` stores USB interface state, input device, interrupt URB, coherent report buffer, DMA address, name, and physical path. Main callbacks are `usb_acecad_probe`, `usb_acecad_disconnect`, `usb_acecad_open`, `usb_acecad_close`, and `usb_acecad_irq`.

## Control Flow
Probe validates a single interrupt-in endpoint, allocates input and URB resources, fills names and IDs, configures event and absolute-axis capabilities based on `driver_info`, and registers the input device. Open submits the interrupt URB. The IRQ callback decodes an 8-byte report, reports proximity and pen data when in range, syncs, and resubmits the URB. Disconnect unregisters input and frees USB resources.

## Dependencies
The driver depends on USB input helpers, coherent USB DMA allocation, interrupt URBs, and the input core. Device matching uses Acecad vendor/product IDs.

## Integration Points
It registers as `usb_acecad` through `module_usb_driver()` and exposes an input device parented to the USB interface. Userspace consumes events via evdev or other input handlers.

## Risks
The parser assumes the report layout and only reports coordinates while proximity is asserted. Endpoint size is capped at 8 bytes, so unexpected report formats could be truncated. URB resubmission failures stop event delivery.

## Test/Build Signals
Build follows `CONFIG_TABLET_USB_ACECAD`. Runtime signals include USB ID matching, input device registration with expected ABS ranges, URB submission on open, and decoded events during pen movement.
