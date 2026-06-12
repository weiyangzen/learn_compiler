# Research: sources/linux/drivers/usb/serial/aircable.c

## Purpose
This file implements the USB serial driver for AIRcable Bluetooth dongles. The device has a firmware/control interface and a serial interface, and this driver binds only to the interface with bulk endpoints.

## Important APIs/Data Structures
- `id_table` matches vendor `0x16ca` and product `0x1502`.
- `aircable_calc_num_ports()` rejects the firmware interface by checking for no bulk-out endpoint.
- `aircable_prepare_write_buffer()` prepends a 4-byte HCI-style header with `0x20 0x29` and a little-endian payload length.
- `aircable_process_read_urb()` splits received data into 64-byte frames and strips read headers when present.
- `aircable_device` is the `struct usb_serial_driver` registration.

## Control Flow
On probe, the USB serial core asks the driver how many ports are present; interfaces without bulk-out endpoints return `-ENODEV`. Writes drain the port write FIFO into a bulk buffer after the AIRcable transmit header. Reads inspect whether packets start with the expected read header and push payload bytes to the tty flip buffer, handling the documented case where excess data may arrive without a header.

## Dependencies
The driver depends on the USB serial core, tty flip-buffer APIs, `kfifo` support embedded in `usb_serial_port`, and unaligned little-endian helpers.

## Integration Points
The driver registers through `module_usb_serial_driver()` and uses generic USB serial throttle/unthrottle callbacks. It relies on the core for open/close and write scheduling while customizing framing.

## Risks
Header detection only checks that byte zero is `RX_HEADER_0`; malformed data with that first byte may be treated as framed. The first interface is ignored based on endpoints rather than interface number, so unusual descriptors could affect binding.

## Test/Build Signals
Build signal is `CONFIG_USB_SERIAL_AIRCABLE=m/y` producing `aircable.o`. Runtime signals include one `ttyUSB` port on the serial interface, correct transmit headers, stripped receive headers, and successful behavior when headerless overflow-style data is received.
