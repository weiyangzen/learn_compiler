# Research: sources/linux/drivers/usb/serial/belkin_sa.c

## Purpose
This file implements the USB serial driver for Belkin, Peracom, GoHubs, HandyLink, and related single-port adapters using the Belkin SA protocol.

## Important APIs/Data Structures
- `id_table` matches the vendor/product IDs defined in `belkin_sa.h`.
- `struct belkin_sa_private` caches control-line state, latest line/modem status, a spinlock, and a `bad_flow_control` quirk flag.
- `BSA_USB_CMD()` sends vendor control requests for baud, line format, flow control, modem lines, and break.
- `belkin_sa_read_int_callback()` updates cached LSR/MSR values from interrupt packets.
- `belkin_sa_set_termios()`, `belkin_sa_tiocmget()`, and `belkin_sa_tiocmset()` implement tty configuration and modem control.

## Control Flow
Port probe allocates private state and marks older firmware revisions as having broken input RTS flow-control behavior. Open submits the interrupt URB, then starts generic USB serial bulk I/O. Interrupt packets update modem and line status under the spinlock and are continuously resubmitted. Bulk reads consume the cached line-status errors and deliver data with tty flags. Termios changes send vendor requests for baud, parity, data bits, stop bits, flow control, and B0 line dropping. Close stops generic I/O and kills the interrupt URB.

## Dependencies
The driver depends on USB serial core callbacks, tty termios APIs, tty flip buffers, spinlocks, and Belkin-specific constants from `belkin_sa.h`.

## Integration Points
It registers as one USB serial driver named `belkin`, exposing a single `ttyUSB` port per adapter. It uses generic USB serial behavior for ordinary bulk I/O while layering device-specific control and status handling on top.

## Risks
The file notes that true modem-control query support is incomplete; it tracks requested and interrupt-reported states. Baud mapping uses `230400 / baud`, so unsupported or unusual rates are quantized. Older firmware disables one flow-control bit through the `bad_flow_control` quirk.

## Test/Build Signals
Build signal is `CONFIG_USB_SERIAL_BELKIN` producing `belkin_sa.o`. Runtime signals include tty attachment, successful interrupt URB resubmission, correct B0 DTR/RTS dropping, visible modem-status changes through `TIOCMGET`, and line-error reporting on parity/frame/break/overrun events.
