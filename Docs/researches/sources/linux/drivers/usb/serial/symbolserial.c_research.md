# Research: sources/linux/drivers/usb/serial/symbolserial.c

## Purpose
`symbolserial.c` implements a USB serial-style driver for Symbol barcode scanners. The device delivers data on an interrupt-in endpoint with a one-byte length header, and the driver exposes the decoded barcode bytes through a single tty port.

## Important APIs/data structures
The registered `symbol_device` requires one interrupt-in endpoint and provides `port_probe`, `port_remove`, `open`, `close`, `throttle`, `unthrottle`, and `read_int_callback`. `id_table` contains the Symbol USB product match.

`struct symbol_private` stores `throttled` and `actually_throttled` flags under a spinlock. These flags decide whether the interrupt URB is immediately resubmitted after a packet or deferred until unthrottle.

## Control flow
`symbol_port_probe()` allocates private throttle state. `symbol_open()` clears throttle state and submits `port->interrupt_in_urb`. `symbol_int_callback()` handles successful interrupt transfers by treating byte 0 as the data length, clamping it to the available bytes, inserting bytes 1..N into the tty flip buffer, and pushing the buffer. It then either resubmits the interrupt URB or records that reads are actually paused because the tty layer throttled the port.

`symbol_throttle()` marks the port throttled. `symbol_unthrottle()` clears throttle state and resubmits the interrupt URB only if a callback had previously deferred resubmission. `symbol_close()` kills the interrupt URB.

## Dependencies
The file depends on the USB serial core for device matching, tty-port creation, interrupt URB allocation, and tty throttle/unthrottle dispatch. It uses tty flip-buffer helpers and USB URB submission APIs.

## Integration points
The driver integrates with `usb-serial.c` through a `read_int_callback` rather than the normal bulk read path. It integrates with tty backpressure via `throttle` and `unthrottle`, preventing further interrupt URB resubmission while the tty layer is not ready to consume data. Userspace receives scanner data as a byte stream with the hardware length header removed.

## Risks
The protocol only has a one-byte length header, so oversized or inconsistent hardware packets are clamped rather than reported as hard errors. Data can be delayed while throttled, and only one interrupt URB is used. A resubmit failure stops input until the port is reopened or another path submits the URB. There is no custom write path, reflecting a receive-oriented device.

## Test/build signals
Build signals include successful compilation with interrupt-in endpoint support. Runtime checks should cover binding to the Symbol ID, open submitting the interrupt URB, short-packet handling, length-header clamping, tty delivery of barcode payload bytes, throttle deferring URB resubmission, unthrottle restarting reads, and close killing the interrupt URB cleanly.
