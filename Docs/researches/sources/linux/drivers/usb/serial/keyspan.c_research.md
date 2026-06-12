# Research: sources/linux/drivers/usb/serial/keyspan.c

## Purpose
This file implements the Linux USB serial driver for the larger Keyspan USB-to-serial adapter family. It covers pre-renumeration firmware loading, post-firmware binding for one-, two-, and four-port adapters, per-product endpoint layouts, baud programming, modem-control state, bulk/interrupt URB setup, receive decoding, and format-specific control messages.

## Important APIs/Data Structures
- `struct keyspan_device_details` is the product descriptor used by probe/startup paths. It records product id, message format (`msg_usa26`, `msg_usa28`, `msg_usa49`, `msg_usa90`, `msg_usa67`), port count, endpoint numbers, endpoint flipping behavior, baud callback, and baud clock.
- `struct keyspan_serial_private` owns serial-wide buffers and URBs for status, global control, global data, and control request storage.
- `struct keyspan_port_private` owns per-port input/output buffers, data/control/ack URBs, flip indices, line state (`rts_state`, `dtr_state`, `cts_state`, `dcd_state`, `ri_state`, `dsr_state`), cached baud/cflag values, flow-control mode, and resend state for delayed setup messages.
- `keyspan_pre_device`, `keyspan_1port_device`, `keyspan_2port_device`, and `keyspan_4port_device` are the `usb_serial_driver` registrations for firmwareless and real devices.
- The file includes `keyspan_usa26msg.h`, `keyspan_usa28msg.h`, `keyspan_usa49msg.h`, `keyspan_usa90msg.h`, and `keyspan_usa67msg.h` for device message layouts and bit definitions.

## Control Flow
Pre-renumeration devices bind to `keyspan_pre_device`; `keyspan_fake_startup()` selects a firmware image from the pre-firmware product id and downloads it with `ezusb_fx1_ihex_firmware_download()`, then returns so the device can re-enumerate. Real devices enter `keyspan_startup()`, which matches the product id against `keyspan_devices`, allocates serial-wide private data and buffers, calls `keyspan_setup_urbs()`, and submits persistent status/data URBs when present.

Per-port probing allocates buffers and creates input, output, ack, and control URBs from the endpoint map in `keyspan_device_details`. `keyspan_open()` initializes default line state, submits input URBs, derives initial baud/flow settings from the tty, and sends an open setup message. `keyspan_write()` fragments outgoing tty bytes into format-specific endpoint packets, uses endpoint flipping where required, submits bulk output URBs, and records transmit start times. `keyspan_set_termios()`, `keyspan_tiocmset()`, `keyspan_dtr_rts()`, and `keyspan_break_ctl()` update cached state and dispatch a setup message through `keyspan_send_setup()`.

Receive callbacks are grouped by message format. `usa26_indat_callback()`, `usa28_indat_callback()`, `usa49_indat_callback()`, `usa49wg_indat_callback()`, and `usa90_indat_callback()` decode incoming packet formats and push data/errors into the tty flip buffer. Status callbacks update modem input states and hang up on DCD changes. Close and disconnect paths kill outstanding URBs, send close setup when possible, and free serial/port resources in release/remove hooks.

## Dependencies
The driver depends on the USB serial core (`linux/usb/serial.h`), tty flip-buffer APIs, URB allocation/submission/killing, `linux/usb/ezusb.h` firmware-loading helpers, kernel timing (`jiffies`, `mdelay`), and the Keyspan message-format headers in this same directory. Firmware files under `keyspan/*.fw` are declared with `MODULE_FIRMWARE()`.

## Integration Points
The primary integration point is `module_usb_serial_driver(serial_drivers, keyspan_ids_combined)`, which registers all Keyspan variants with the usb-serial core. TTY integration is through `.open`, `.close`, `.write`, `.write_room`, `.set_termios`, `.break_ctl`, `.tiocmget`, `.tiocmset`, and `.dtr_rts`. Product-specific behavior is isolated by `keyspan_device_details`, the callback table, and message-header structs, allowing common tty operations to produce different wire messages.

## Risks
- The driver has many format-specific packet layouts and endpoint maps; a wrong endpoint, flip bit, or message field can silently break a subset of devices.
- Setup-message resend logic depends on URB status and `resend_cont`; racing termios/control updates with in-flight control URBs can delay or drop state changes.
- Several receive paths only partially map device error reporting; break and overrun localization are noted as imperfect in the protocol comments.
- Firmware loading is product-id sensitive, so missing firmware files or incorrect pre/post-renumeration ids leave the real driver unbound.
- The code uses fixed packet sizes and manual buffer offsets, so changes to message structs or endpoint packet sizes require careful cross-checking against the hardware protocol.

## Test/Build Signals
Build signals are normal kernel module compilation of `keyspan.c` with all included message headers and availability of declared firmware names for runtime. Runtime validation should cover pre-firmware upload, post-renumeration binding, open/close on one-, two-, and four-port devices, data transfer in both directions, termios baud/parity/stop-bit changes, RTS/DTR changes, CTS flow control, break control, DCD hangup behavior, and disconnect while URBs are active.
