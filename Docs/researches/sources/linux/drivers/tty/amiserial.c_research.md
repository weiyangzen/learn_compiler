# Research: sources/linux/drivers/tty/amiserial.c

## Purpose
This file implements the built-in Amiga serial port driver as a Linux TTY serial driver. It adapts legacy 16550-style serial driver logic to Amiga custom-chip registers, provides interrupt-driven RX/TX, modem-control handling, termios and ioctl support, proc reporting, platform-driver registration, and optional early/system console output on `ttyS`.

## Important APIs and Data Structures
- `struct serial_state` holds the single-port runtime state: `tty_port`, transmit circular buffer, async counters, baud/divisor data, status masks, interrupt-enable shadow, modem-control shadow, and high-priority XON/XOFF character.
- `serial_ops` implements TTY operations such as open, close, write, flush, throttle, unthrottle, ioctl, termios, stop/start, hangup, break control, modem control, serial info, and proc output.
- `amiga_port_ops` provides `carrier_raised` and `dtr_rts` callbacks for the TTY port layer.
- Interrupt handlers are `ser_rx_int()`, `ser_tx_int()`, and `ser_vbl_int()`, backed by `receive_chars()`, `transmit_chars()`, and `check_modem_status()`.
- Probe/remove entry points are `amiga_serial_probe()` and `amiga_serial_remove()` through `module_platform_driver_probe()`.

## Control Flow
Probe allocates a one-line TTY driver named `amiserial`/`ttyS`, links the single `tty_port`, registers the driver, sets the Amiga baud base, requests TX and RX IRQs, disables and clears pending hardware interrupts, configures CIA modem-control pin directions, and stores platform data. Open increments the port count, binds `tty->driver_data`, starts the port if needed, and blocks until ready via `tty_port_block_til_ready()`.

Startup allocates the transmit buffer, clears receive interrupts, requests the vertical blank IRQ for modem-status polling, enables RX/TX hardware interrupts, initializes DTR/RTS based on baud, applies termios speed, and marks the port initialized. RX interrupts read `amiga_custom.serdatr`, translate break/overrun/status into TTY flags, update counters, and push flip-buffer data. TX interrupts drain the circular buffer or high-priority `x_char` into `amiga_custom.serdat`, disable TX interrupts when empty or stopped, and wake the TTY layer when space returns. Close waits for transmit drain, shuts down hardware/IRQs, flushes buffers and line discipline, and completes TTY port close.

## Dependencies
The driver depends on Linux TTY, serial, console, interrupt, platform-device, seq-file, and user-copy APIs. Hardware dependencies are Amiga-specific headers and symbols: `amiga_custom`, `ciab`, `amiga_colorclock`, `IRQ_AMIGA_TBE`, `IRQ_AMIGA_RBF`, `IRQ_AMIGA_VERTB`, and Amiga interrupt/control bits. It uses UART status/control constants as state abstractions even though the hardware is not a 16550 UART.

## Integration Points
The build is selected by `CONFIG_AMIGA_BUILTIN_SERIAL` in `drivers/tty/Makefile`. The platform device name is `amiga-serial`, with module alias `platform:amiga-serial`. When `CONFIG_SERIAL_CONSOLE` is enabled and the driver is built-in, `console_initcall()` registers a `ttyS` console on Amiga machines. The TTY core sees the port at major `TTY_MAJOR`, minor start 64, matching the file comment that the built-in Amiga port owns `ttyS0` minor 64.

## Risks
This is a legacy single-port driver with heavy local IRQ disabling and direct hardware register access; races around open/close, IRQ freeing, and `tty` pointer lifetime are the main risk. Modem status is polled from vertical blank interrupts rather than hardware modem interrupts, so flow-control and carrier timing are approximate. The code preserves older serial ioctl behavior and deprecated SPD flags. Error handling around startup allows privileged users to continue after VBL IRQ request failure by setting `TTY_IO_ERROR`, which can hide partial initialization.

## Test/Build Signals
Build signals include successful compilation on Amiga-capable m68k configurations with `CONFIG_AMIGA_BUILTIN_SERIAL`, plus optional console compilation when `CONFIG_SERIAL_CONSOLE` is built-in. Runtime signals include the kernel log message identifying `ttyS0` as the Amiga built-in serial port, functional open/write/read through `/dev/ttyS0`, RX/TX IRQ activity, correct DTR/RTS and carrier behavior through TTY ioctls, `/proc` serial info output, and console output when booted with an appropriate `console=ttyS...` setup.
