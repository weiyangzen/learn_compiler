# Research: sources/linux/drivers/usb/serial/mct_u232.c

## Purpose
This file implements the usb-serial driver for Magic Control Technology U232 USB-RS232 converters and compatible Sitecom, D-Link, and Belkin devices. It handles baud/LCR/MCR vendor requests, modem-status polling/interrupts, a second interrupt-in endpoint used as the read URB, tty termios, break control, throttling, and modem-control ioctls.

## Important APIs/Data Structures
- `struct mct_u232_private` stores the special read URB, a spinlock, modem control state, last LCR/LSR/MSR values, and throttle flags.
- `mct_u232_calculate_baud_rate()` maps tty baud to either divisor values or product-specific baud codes for Sitecom/Belkin variants.
- `mct_u232_set_baud_rate()`, `mct_u232_set_line_ctrl()`, `mct_u232_set_modem_ctrl()`, and `mct_u232_get_modem_stat()` wrap vendor control messages from `mct_u232.h`.
- `mct_u232_msr_to_icount()` and `mct_u232_msr_to_state()` translate MSR bits into serial counters and `TIOCM_*` state.
- `mct_u232_device` registers callbacks for open, close, dtr/rts, throttle, unthrottle, read interrupt, termios, break, tiocmget/set, tiocmiwait, get_icount, and port probe/remove.

## Control Flow
Port probe verifies the expected second interrupt-in endpoint exists, stores its URB as `priv->read_urb`, redirects its context to the real port, and allocates private state. Open applies a Sitecom bulk-out size workaround, initializes DTR/RTS when baud is nonzero, sets default 8N1 line control, reads modem status, submits the read URB, and submits the normal interrupt-in URB.

The read interrupt callback handles two roles. If the URB buffer length is larger than two bytes, it treats the URB as the data pipe and pushes bytes into the tty buffer. Otherwise it treats bytes as MSR/LSR status, updates cached modem state and icount counters, wakes delta waiters, and resubmits the URB. Termios changes compute baud, reassert or clear DTR/RTS on B0 transitions, build LCR bits for data/parity/stop settings, update cached state, send baud and LCR requests, and update modem control. Break control toggles the LCR break bit. Throttle/unthrottle set rx flags and control read URB resubmission.

## Dependencies
The driver depends on usb-serial, tty and serial core APIs, `linux/unaligned.h`, spinlocks, and `mct_u232.h` for protocol constants. It also relies on generic usb-serial helpers for close, tiocmiwait, get_icount, and likely bulk write behavior.

## Integration Points
`module_usb_serial_driver(serial_drivers, id_table)` registers supported MCT and compatible USB ids. TTY integration is broad: line settings, break, modem control, throttling, and modem wait/counter APIs are all mapped to the adapter protocol. The driver also adapts to product-specific baud encoding and packet-size quirks based on USB product id.

## Risks
- The protocol is reverse engineered, and comments identify incomplete or uncertain DTR/RTS and line-error handling.
- The driver uses a second interrupt-in endpoint as a data read URB; endpoint layout assumptions are enforced at probe but remain device-specific.
- Sitecom/Belkin baud codes differ from normal divisor devices, so product-id detection is critical.
- LSR error reporting is mostly disabled under `#if 0`, so parity/framing/overrun/break status may not propagate to tty input.
- Throttle handling must coordinate with URB resubmission to avoid receive stalls or data delivery after throttle.

## Test/Build Signals
Build validation is successful compilation with `mct_u232.h` and generic usb-serial APIs. Runtime validation should cover each USB id, endpoint probing, open with DTR/RTS and default LCR, baud changes for divisor and Sitecom/Belkin code paths, parity/data/stop settings, break on/off, modem status interrupts and `TIOCMGET/TIOCMSET`, tiocmiwait/icount updates, throttle/unthrottle behavior, Sitecom 16-byte output workaround, and disconnect while both read URBs are active.
