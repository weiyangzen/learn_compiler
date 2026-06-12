# Research: sources/linux/drivers/usb/serial/spcp8x5.c

## Purpose
`spcp8x5.c` implements a one-port USB serial driver for SPCP8x5-family adapters. It configures UART format, baud rate, modem-control lines, carrier detection, and optional working modes through vendor-specific control requests, while delegating data transfer to the generic USB serial bulk path.

## Important APIs/data structures
The registered driver is `spcp8x5_device`, with callbacks for `probe`, `port_probe`, `port_remove`, `open`, `dtr_rts`, `carrier_raised`, `set_termios`, `init_termios`, `tiocmget`, and `tiocmset`. `id_table` contains product IDs and per-device quirk bits.

`struct spcp8x5_private` stores quirk flags, a spinlock, and cached modem-control state in `line_control`. Quirk flags include `SPCP825_QUIRK_NO_UART_STATUS` and `SPCP825_QUIRK_NO_WORK_MODE`, which suppress status or working-mode control requests for devices that do not support them.

## Control flow
`spcp8x5_probe()` stores the matching USB ID record as serial-private data so `spcp8x5_port_probe()` can copy `driver_info` into port-private quirks. Port probe also initializes the lock and sets a drain delay. `spcp8x5_open()` clears endpoint halts, sends an initialization control request, applies cached DTR/RTS state, configures termios if a tty exists, and then starts generic USB serial I/O.

`spcp8x5_set_termios()` skips work when tty hardware settings did not change, restores DTR/RTS when leaving B0, maps supported baud rates to device-specific codes, maps CS5-CS8, stop bits, and parity into a two-byte UART format word, and sends `SET_UART_FORMAT`. If CRTSCTS is enabled it asks the adapter to enter a hardware-flow-control working mode. `spcp8x5_tiocmset()` updates cached DTR/RTS under lock and sends the MCR value; `spcp8x5_tiocmget()` combines cached output bits with live modem status from `GET_UART_STATUS`.

## Dependencies
The driver depends on the USB serial core for endpoint setup, generic open/read/write/close behavior, tty termios helpers, and carrier handling. Vendor control messages are sent with `usb_control_msg()` to endpoint zero. Modem-control constants map to Linux tty `TIOCM_*` and device-specific MCR/MSR bits.

## Integration points
The USB serial core uses `carrier_raised` and `dtr_rts` through tty-port operations in `usb-serial.c`. Generic bulk transfer handles data, while this file supplies only control-plane policy and initial termios. Userspace-visible integration is through termios changes, carrier detection, and `TIOCMGET/TIOCMSET`.

## Risks
Unsupported baud rates fall back by leaving `buf[0]` at its initialized value unless the code enters the special fallback cases; this can surprise callers that requested an unsupported rate. Devices with `NO_UART_STATUS` return `-EPERM` for modem status and control-line setting, which affects carrier handling and ioctls. Hardware-flow-control setup is one-way in this code path: enabling CRTSCTS sends a work-mode request, but clearing it does not explicitly restore a non-flow-control mode. All control transfers use short timeouts, so slow devices may fail open or termios changes.

## Test/build signals
Build validation should cover all product IDs and quirk constants. Runtime checks should include open after endpoint halt clear, default 115200 termios initialization, baud/word/parity/stop-bit configuration, DTR/RTS setting and clearing, `TIOCMGET` with and without status quirks, carrier behavior when DCD is absent or set, and generic bulk read/write operation after the control-plane setup.
