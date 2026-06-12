# Research: sources/linux/drivers/usb/serial/ir-usb.c

## Purpose
This file implements a USB serial driver that exposes USB IrDA dongles as a simple "dumb" serial tty rather than a full IrDA network stack. It discovers the USB IrDA class descriptor, tracks the device's BOF and baud framing requirements, prefixes outgoing packets with IrDA USB headers, strips incoming headers, and supports speed changes through header-only bulk packets.

## Important APIs and Data Structures
The main driver object is `ir_device`, a `struct usb_serial_driver` with one bulk IN endpoint, one bulk OUT endpoint, one port, custom attach, write, write-room, write-completion, read-processing, and termios callbacks. Registration is manual through `ir_init()` and `ir_exit()` so the optional `buffer_size` module parameter can override bulk buffer sizes before registration.

`ir_id_table` matches a few explicit dongle IDs and any interface with USB application-specific IrDA subclass information. The file uses `struct usb_irda_cs_descriptor` from `<linux/usb/irda.h>` to read capabilities such as supported rates and additional BOFs. Global state `ir_baud`, `ir_xbof`, and `ir_add_bof` stores the current USB IrDA header fields; the file notes this means only one such device is represented correctly system-wide.

## Control Flow
`ir_startup()` calls `irda_usb_find_class_desc()` to issue `USB_REQ_CS_IRDA_GET_CLASS_DESC` on interface 0. It rejects devices with missing, short, or wrong-type class descriptors, logs supported speeds, maps `bmAdditionalBOFs` into an integer BOF count, and frees the descriptor.

`ir_set_termios()` maps tty baud rates from 2400 through 4000000 to USB IrDA line-speed bits, defaults unsupported speeds to 9600, computes `ir_xbof` either from the module parameter `xbof` or the descriptor-provided BOF count, restores all non-speed hardware termios fields from the old termios because only speed changes are supported, and sends a one-byte bulk packet containing the new BOF/baud header. `ir_write()` reserves the single write URB, limits payload to `bulk_out_size - 1`, stores the header byte at offset 0, copies user data after it, submits with `URB_ZERO_PACKET`, and returns the number of payload bytes accepted. `ir_write_bulk_callback()` frees the single write URB slot, subtracts the header-adjusted byte count from `tx_bytes`, handles terminal URB errors, and wakes the port.

On receive, `ir_process_read_urb()` ignores empty packets, updates the global baud nibble if the incoming header reports a change, drops header-only packets, and pushes payload bytes after the first header byte to the tty flip buffer. `ir_write_room()` reports only one write URB worth of payload space minus the header byte.

## Dependencies
The driver depends on the Linux USB serial core, tty flip buffers, USB bulk and control messaging, USB IrDA class definitions, module init/exit infrastructure, and spinlocked USB serial write-URB accounting. It borrows protocol behavior from the USB IrDA class specification and from the network IrDA USB driver lineage mentioned in comments.

## Integration Points
USB enumeration binds either explicit devices or class-compatible IrDA interfaces. The tty layer sees a serial port with custom write-room and termios behavior. USB IrDA class descriptor fields seed initial BOF handling, while the `xbof` module parameter can override the class-provided value. The `buffer_size` module parameter modifies the driver object's bulk buffer sizes before USB serial registration.

## Risks
The file uses global `ir_baud`, `ir_xbof`, and `ir_add_bof`, so multiple attached devices can corrupt each other's framing state. Baud selection is not validated against the rates advertised by the descriptor despite a FIXME. Only speed changes are supported; other termios hardware settings are copied back from the old termios. The write path has only one write URB slot and returns zero when busy rather than queuing. Header accounting must stay correct because every transmitted and received packet has a one-byte USB IrDA header.

## Test and Build Signals
Build signals include availability of USB IrDA descriptor definitions and USB serial registration APIs. Runtime signals include successful class descriptor retrieval, rejection of devices without a valid IrDA descriptor, correct BOF mapping for descriptor and module-parameter values, one-byte header packets on speed changes, outgoing payload prefixing, incoming header stripping, accurate write-room reporting as `bulk_out_size - 1`, and safe handling of write URB errors or disconnected URBs.
