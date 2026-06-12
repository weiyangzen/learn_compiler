# Research: sources/linux/drivers/usb/serial/usb_debug.c

## Purpose
`usb_debug.c` implements USB serial support for USB debug cables and xHCI debug capability devices. It exposes a one-port tty and emulates serial break signaling with a fixed byte pattern because the hardware does not support a real serial break.

## Important APIs/data structures
The file defines two `struct usb_serial_driver` instances: `debug_device` for the generic debug cable ID and `dbc_device` for xHCI debug capability IDs. Both provide `break_ctl`, `init_termios`, and `process_read_urb`; `debug_device` also sets `bulk_out_size` to `USB_DEBUG_MAX_PACKET_SIZE`.

`USB_DEBUG_BRK` is the eight-byte sentinel used to emulate break. `id_table`, `dbc_id_table`, and `id_table_combined` provide matching and module autoload metadata.

## Control flow
`usb_debug_break_ctl()` sends the sentinel pattern through `usb_serial_generic_write()` when break is asserted and does nothing when break is cleared. `usb_debug_process_read_urb()` checks whether a received URB exactly equals the sentinel; if so it calls `usb_serial_handle_break()` and suppresses normal data delivery. Otherwise it delegates to `usb_serial_generic_process_read_urb()`. `usb_debug_init_termios()` disables echo and echoed newline in the tty's local flags.

## Dependencies
The driver depends on USB serial generic write and read processing, tty termios state, `usb_serial_handle_break()`, and normal USB serial registration through `module_usb_serial_driver()`.

## Integration points
The file integrates with the USB serial core as two closely related one-port subdrivers. Break handling integrates with tty break notification on receive and tty `break_ctl` on transmit. Termios initialization changes the tty defaults for debug-console usability.

## Risks
Any payload exactly matching the sentinel pattern is interpreted as a break and not delivered as data. The generic debug and xHCI DBC devices have slightly different driver objects but share behavior, so changes must preserve both ID tables. The emulated break pattern is protocol convention rather than hardware state.

## Test/build signals
Build validation should cover both driver objects and the combined module device table. Runtime tests should verify binding to debug and xHCI DBC IDs, termios echo suppression on first open, normal generic read/write behavior, outbound break pattern generation, inbound sentinel-to-break conversion, and no data delivery for break packets.
