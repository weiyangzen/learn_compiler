# Research: sources/linux/drivers/usb/serial/kl5kusb105.c

## Purpose
This file implements the usb-serial driver for KLSI KL5KUSB105D / PalmConnect USB-to-RS232 adapters. It provides one tty port, vendor commands for port settings and read enable/disable, packetized bulk data handling with a two-byte length prefix, limited termios support, and modem-status polling.

## Important APIs/Data Structures
- `struct klsi_105_port_settings` is the vendor control payload with packet length, encoded baudrate, databits, and two reverse-engineered unknown bytes.
- `struct klsi_105_private` stores the current settings, cached modem line state, and a spinlock.
- `klsi_105_chg_port_settings()` sends `KL5KUSB105A_SIO_SET_DATA`.
- `klsi_105_get_line_state()` sends `KL5KUSB105A_SIO_POLL` and maps status bits to `TIOCM_DSR` and `TIOCM_CTS`.
- `klsi_105_prepare_write_buffer()` and `klsi_105_process_read_urb()` implement the adapter's length-prefixed data framing.
- `kl5kusb105d_device` registers the usb-serial callbacks for open, close, termios, tiocmget, generic throttle/unthrottle, and data processing.

## Control Flow
Port probe allocates and initializes default settings: packet length `5`, 9600 baud, 8 data bits, and unknown byte values `0`/`1`. Open sends those defaults to the device, starts the generic usb-serial read/write path, sends `READ_ON`, polls line state, and caches it. If enabling or polling fails, open disables reading and closes generic resources.

Writes are prepared by taking bytes from the serial write fifo, placing them after a two-byte little-endian length header, and returning the full packet length. Reads discard empty or malformed URBs, read the little-endian payload length from the first two bytes, clamp it to the actual URB length, and push the payload into the tty flip buffer. Termios changes update encoded baud and 7/8 data bits under lock, reject 5/6 data bits, clear unsupported parity/stop/flow-control flags, and send the new settings to the device.

## Dependencies
The driver depends on the usb-serial core, tty flip buffers, `linux/unaligned.h` helpers for little-endian length fields, spinlocks, and `kl5kusb105.h` for vendor ids, request numbers, baud encodings, data-bit encodings, and line-state masks.

## Integration Points
`module_usb_serial_driver(serial_drivers, id_table)` binds the PalmConnect VID/PID to `kl5kusb105d_device`. The driver delegates standard fifo/URB mechanics to usb-serial generic open/close/throttle/unthrottle while providing adapter-specific packet framing and termios callbacks.

## Risks
- Much of the protocol is reverse engineered; unknown settings bytes and modem-line masks are explicitly uncertain.
- `KL5KUSB105A_DSR` and `KL5KUSB105A_CTS` are defined identically in the header, so modem status granularity is suspect.
- Unsupported baud/data/parity/stop/flow modes are silently coerced or cleared, which may surprise tty users.
- B0 hangup handling is marked FIXME and not implemented.
- Packet length mismatch handling clamps rather than fails, which avoids overflow but can hide firmware/transport issues.

## Test/Build Signals
Build validation is successful compilation with `kl5kusb105.h` and usb-serial APIs. Runtime validation should include open/close READ_ON/READ_OFF, default 9600 8-bit setup, write packets with correct two-byte length, read packets with normal, empty, short, and length-mismatch data, termios changes for supported and unsupported modes, `TIOCMGET`, and disconnect during active reads.
