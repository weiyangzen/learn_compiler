# Research: sources/linux/drivers/usb/serial/omninet.c

## Purpose

`omninet.c` implements the USB serial driver for ZyXEL omni.net USB devices and a rebranded BT IgnitionPro device. The hardware exchanges fixed 64-byte USB frames with a four-byte protocol header, so the driver adapts usb-serial read/write operations to that framing.

## Important APIs and Data Structures

- `id_table[]`: matches ZyXEL vendor ID `0x0586` with omni.net product IDs `0x1000`, `0x1500`, and `0x2000`.
- `struct usb_serial_driver zyxel_omninet_device`: declares the usb-serial driver, requires two bulk-out endpoints, remaps endpoint use through `calc_num_ports`, and provides custom read and write framing callbacks.
- `struct omninet_header`: four-byte protocol header containing `oh_seq`, `oh_len`, `oh_xxx`, and `oh_pad`.
- `struct omninet_data`: per-port state containing `od_outseq`, the outbound sequence counter.
- Constants `OMNINET_HEADERLEN`, `OMNINET_BULKOUTSIZE`, and `OMNINET_PAYLOADSIZE`: encode the 4-byte header plus 60-byte payload inside a fixed 64-byte transfer.

## Control Flow

`omninet_calc_num_ports()` adapts endpoint selection before port creation. Although the device exposes two bulk-out endpoints, the single TTY port uses the second one, so the function assigns `epds->bulk_out[0] = epds->bulk_out[1]`, sets `num_bulk_out` to one, and returns one logical port.

`omninet_port_probe()` allocates `struct omninet_data` and stores it on the port. `omninet_port_remove()` frees it.

Inbound bulk URBs are processed by `omninet_process_read_urb()`. It treats the first four bytes as `struct omninet_header`, ignores empty or header-only packets, limits payload length to the smaller of the USB transfer's remaining bytes and `hdr->oh_len`, and pushes that payload into the TTY flip buffer.

Outbound writes are handled by `omninet_prepare_write_buffer()`. It copies up to 60 bytes from the port write FIFO after the four-byte header, increments and stores the sequence number, records payload length, sets `oh_xxx` to `0x03`, clears padding, and always returns 64 so every bulk-out transfer is a full-size protocol frame.

## Dependencies

- USB serial core for endpoint remapping, port probe/remove, write FIFO access, and process/prepare callbacks.
- USB core indirectly through usb-serial bulk URB management.
- TTY flip-buffer APIs for receive delivery.
- Kernel allocation and kfifo helpers.

## Integration Points

- USB device matching and module aliases are provided through `MODULE_DEVICE_TABLE` and `module_usb_serial_driver()`.
- The driver's `calc_num_ports` callback is central to integration because it converts a two-bulk-out device into one logical serial port using the second output endpoint.
- The usb-serial generic write path calls `prepare_write_buffer`, letting this driver frame writes without owning its own write URB pool.
- The receive path integrates through `process_read_urb` rather than a lower-level bulk callback.

## Risks

- The protocol fields other than length and outbound sequence are only partially understood, as documented in the source comments.
- `omninet_process_read_urb()` trusts that `urb->transfer_buffer` is large enough for a header when `actual_length > OMNINET_HEADERLEN`; the usb-serial core owns actual buffer sizing.
- Every write consumes a full 64-byte USB transfer even for tiny payloads, which is protocol-correct but has throughput and latency implications.
- The endpoint remap assumes the second bulk-out endpoint is present and is the correct data endpoint; missing or unusual descriptors would break attach.

## Test and Build Signals

- Build coverage requires the Omninet usb-serial driver and standard usb-serial core.
- Runtime tests should verify binding all listed IDs, correct selection of the second bulk-out endpoint, fixed 64-byte write frames, sequence increments, payload truncation to 60 bytes, receive length clamping, and open/close behavior through generic usb-serial paths.
- Protocol tests should include empty packets, header-only packets, `oh_len` shorter than actual payload, and `oh_len` longer than actual payload.
