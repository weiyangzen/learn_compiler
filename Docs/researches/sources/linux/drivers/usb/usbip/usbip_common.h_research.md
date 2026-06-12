# Research: sources/linux/drivers/usb/usbip/usbip_common.h

## Purpose
This header defines the shared USB/IP protocol, debug infrastructure, event constants, common device state, exported helper prototypes, and small inline helpers used by host, VHCI, and VUDC drivers.

## Important APIs and Data Structures
Protocol structures include `usbip_header_basic`, command-specific submit/unlink headers, `struct usbip_header`, and packed `usbip_iso_packet_descriptor`. `enum usbip_side` distinguishes VHCI, stub host, and VUDC roles. `struct usbip_device` stores role, status, socket, RX/TX tasks, event bits, event waitqueue, sysfs lock, status lock, and role-specific event-handler callbacks.

## Control Flow
The header has no runtime flow, but it establishes the wire commands `USBIP_CMD_SUBMIT`, `USBIP_CMD_UNLINK`, `USBIP_RET_SUBMIT`, and `USBIP_RET_UNLINK`. Event macros combine shutdown, reset, unusable, and bye bits into role-specific events. Callers use exported helpers for receive, PDU packing, endian correction, iso descriptors, event handling, and optional KCOV remote coverage.

## Dependencies
It depends on kernel device, socket, USB, spinlock, waitqueue, task, KCOV, and UAPI USB/IP definitions. Role-specific files depend on this header for the shared contract and exported symbols.

## Integration Points
`stub.h`, `vhci.h`, and `vudc.h` embed `struct usbip_device` in their role-specific device structures. `usbip_common.c` implements the declared helpers, while `usbip_event.c` implements the event-handler APIs.

## Risks
Protocol structures are packed wire contracts; field changes would break userspace and peer drivers. Event macros reuse common bits but map to role-specific recovery semantics, so callers must choose the correct role family. Debug flag bit positions overlap between stub and VHCI role-specific domains by design.

## Test and Build Signals
Build signals include consistent structure definitions across all role modules and UAPI compatibility. Runtime signals include correct command decoding, role-appropriate event handling, debug masks selecting expected logs, and KCOV hooks compiling both with and without `CONFIG_KCOV`.
