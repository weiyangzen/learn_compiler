# Research: sources/linux/include/uapi/linux/usb/raw_gadget.h

## Purpose
This header defines the raw USB gadget userspace ABI, exposing a low-level interface for emulating USB devices directly from userspace.

## Important APIs/Data Structures
`struct usb_raw_init` selects speed, driver name, and UDC name. `enum usb_raw_event_type` describes connect, control, suspend, resume, reset, disconnect, and completion events. `struct usb_raw_event`, `usb_raw_ep_io`, endpoint capability/limit/info structures, and `usb_raw_eps_info` define event and endpoint I/O payloads. Ioctls initialize, run, fetch events, read/write endpoint zero, enable/disable/read/write endpoints, configure, set VBUS draw, query endpoint info, stall endpoint zero, and set/clear/wedge halt.

## Control Flow
Userspace initializes the raw gadget, starts it, fetches events, responds to control requests through EP0, enables endpoints using descriptors, and performs endpoint reads/writes. Endpoint halt and configuration ioctls drive USB state transitions.

## Dependencies
It relies on Linux types, ioctl macros, and USB endpoint descriptor definitions from related headers.

## Integration Points
It integrates USB device emulators, fuzzers, and test tools with UDC hardware through the kernel raw gadget driver.

## Risks
This ABI is intentionally low-level. Userspace must implement correct USB protocol behavior, validate endpoint capabilities, and avoid invalid flags or endpoint addresses.

## Test/Build Signals
Build signals include compiling raw-gadget tools. Runtime signals include successful initialization on a UDC, event delivery, EP0 control transfers, endpoint enablement, and data I/O.
