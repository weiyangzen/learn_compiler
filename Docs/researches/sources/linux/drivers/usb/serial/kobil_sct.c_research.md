# Research: sources/linux/drivers/usb/serial/kobil_sct.c

## Purpose
This file implements the usb-serial driver for KOBIL USB smart-card terminals, including USB TWIN, KAAN variants, SecOVID Reader Plus, B1 Professional, and KAAN Professional. It exposes one tty port and translates tty writes, termios settings, modem control, and flush ioctl into KOBIL vendor control and interrupt transfers.

## Important APIs/Data Structures
- `struct kobil_private` stores a 300-byte APDU buffer, current fill/send positions, and product-specific `device_type`.
- `kobil_ctrl_send()` and `kobil_ctrl_recv()` wrap vendor control messages for KOBIL request ids from `kobil_sct.h`.
- `kobil_device` registers usb-serial callbacks including `.ioctl`, `.set_termios`, `.init_termios`, `.tiocmget`, `.tiocmset`, `.open`, `.close`, `.write`, `.write_room`, `.read_int_callback`, and `.write_int_callback`.
- The id table covers Adapter B, Adapter K, USBTWIN, and KAAN SIM products.

## Control Flow
Port probe allocates private state, records the USB product id, and logs the detected reader type. `kobil_open()` allocates a small temporary buffer, reads hardware and firmware versions through vendor requests, sets 9600/even/1-stop and resets queues for Adapter B/K, and submits the interrupt-in URB for product types that need initial reading.

The write path appends tty bytes into `priv->buf` until a complete APDU block is present. Adapter B interprets the length from a different offset than the other supported protocols. When complete, Adapter B/K temporarily stop reading, then send the buffered APDU in chunks no larger than the interrupt-out endpoint size, sleeping between chunks when more remains. After transmission it resets buffer positions and restarts reading for Adapter B/K.

Read interrupt callbacks push received bytes directly to the tty flip buffer and resubmit the interrupt-in URB. `tiocmget` and `tiocmset` use vendor status-line requests except on USBTWIN/KAAN SIM, where ioctl-like modem operations are rejected. `set_termios` supports 1200 and 9600 baud plus parity/stop-bit encoding for Adapter B/K style devices, while USBTWIN/KAAN SIM preserve old hardware settings. `kobil_ioctl()` handles `TCFLSH` by resetting all queues.

## Dependencies
The driver depends on usb-serial, tty flip buffers, interrupt URBs, vendor control messages, `linux/ioctl.h`, and `kobil_sct.h` for request/value constants. It uses `msleep()` pacing during multi-URB APDU writes.

## Integration Points
`module_usb_serial_driver(serial_drivers, id_table)` registers the KOBIL driver. It integrates with tty termios initialization to disable echo and set serial input/output defaults. User-space smart-card stacks interact through the tty device, while APDU framing is inferred from buffered writes.

## Risks
- The write path assumes APDU length fields and buffers until a complete command; malformed or oversized writes return errors or can leave partial buffered state.
- `write_room()` is a FIXME returning a constant 8, which may not reflect actual buffer availability.
- USBTWIN/KAAN SIM intentionally reject some ioctl/modem operations, so behavior differs by product id.
- Interrupt-out URB reuse is synchronous-looking but submits repeatedly with sleeps; error handling logs results but continues through chunks.
- Termios support is narrow: unsupported speeds default to 9600 and CMSPAR is cleared.

## Test/Build Signals
Build validation is successful compilation with `kobil_sct.h` and usb-serial interrupt endpoints. Runtime validation should cover each product id, open hardware/firmware queries, Adapter B/K queue reset and termios setup, APDU buffering and chunked interrupt-out writes, interrupt-in receive resubmission, `TCFLSH`, DTR/RTS control where supported, unsupported ioctl behavior on USBTWIN/KAAN SIM, and close while reads/writes are active.
