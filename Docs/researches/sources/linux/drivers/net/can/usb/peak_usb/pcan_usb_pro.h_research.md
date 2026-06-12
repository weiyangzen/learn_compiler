# Research: sources/linux/drivers/net/can/usb/peak_usb/pcan_usb_pro.h

## Purpose
Defines the PCAN-USB Pro and Pro-FD protocol constants and packed record layouts shared by the Pro backend and the FD-family backend. It covers vendor control request IDs, endpoint addresses, firmware/bootloader information formats, command record IDs, CAN/status/timestamp record formats, LED modes, and shared helper prototypes.

## Important APIs/data structures
Vendor control definitions include `PCAN_USBPRO_REQ_INFO`, `PCAN_USBPRO_REQ_FCT`, `PCAN_USBPRO_INFO_BL`, `PCAN_USBPRO_INFO_FW`, and `PCAN_USBPRO_FCT_DRVLD`. Endpoint macros define command and per-channel message pipes. Packed structs model bootloader info, firmware info, bit timing, bus activity, silent mode, filter, timestamp control, device ID, LED control, RX CAN messages, RX status, timestamp records, and TX CAN messages. `union pcan_usb_pro_rec` overlays all record types for parser dispatch.

The header declares `pcan_usb_pro_probe()`, `pcan_usb_pro_send_req()`, and `pcan_usb_pro_restart_complete()`.

## Control flow
The header has no executable flow, but it defines how Pro messages are constructed and parsed. Backend code writes the first byte of a record as a data type, chooses the matching packed struct from `union pcan_usb_pro_rec`, and uses endpoint and vendor-request constants to route bulk and control transfers.

## Dependencies
It depends on USB direction macros, fixed-width kernel integer types, packed structure layout, and `struct usb_interface`, `struct urb`, and `struct peak_usb_device` declarations from the surrounding PEAK driver includes.

## Integration points
`pcan_usb_pro.c` uses nearly every record definition for its command/RX/TX protocol. `pcan_usb_fd.c` reuses the vendor request path, driver-loaded request, default endpoint constants, Pro interface probe helper for some descriptors, and asynchronous restart completion helper.

## Risks
Packed protocol structures must match firmware exactly; changing field order or width would corrupt USB command and message interpretation. Endpoint constants are shared across classic Pro and FD-family fallback paths, so edits can affect multiple products. The record-size table in `pcan_usb_pro.c` must stay synchronized with these struct definitions.

## Test/build signals
Build signals are successful compilation of both Pro and FD backends using the declared constants, structs, and helper prototypes. Runtime validation appears through successful firmware/bootloader info reads, driver-loaded control requests, endpoint validation, CAN frame TX/RX, status decoding, LED control, and FD-family fallback endpoint operation.
