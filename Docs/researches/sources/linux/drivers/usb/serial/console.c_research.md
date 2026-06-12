# Research: sources/linux/drivers/usb/serial/console.c

## Purpose
This file implements USB serial console support for `ttyUSB` ports when the USB serial core is built into the kernel. It allows a USB-to-serial adapter to act as a system console.

## Important APIs/Data Structures
- `struct usbcons_info` stores the active console port and state fields.
- `usb_console_setup()` parses `console=ttyUSB<n>,<options>` style settings, opens the port, and applies initial termios.
- `usb_console_write()` forwards console output to the device driver's `write()` callback and inserts carriage returns after line feeds.
- `usb_serial_console_init()`, `usb_serial_console_exit()`, and `usb_serial_console_disconnect()` manage console registration and teardown.

## Control Flow
When the first USB serial device with minor zero appears, `usb_serial_console_init()` registers the console. Console setup locates the requested port by minor, takes a runtime-PM reference, creates a fake tty if the driver needs `set_termios()`, opens the underlying driver once, applies parsed baud/parity/bits/flow settings, marks the port as a console, and keeps the serial reference. Writes check that the port remains attached and opened as a console, then call the low-level serial write function in chunks, adding CR after LF. Disconnect exits the console when its port disappears.

## Dependencies
The file depends on the Linux console framework, tty core, USB serial core references and minor lookup, runtime PM, and each device driver's `open`, `write`, and optional `set_termios` callbacks.

## Integration Points
It is compiled into `usbserial.o` when `CONFIG_USB_SERIAL_CONSOLE=y`. It integrates with kernel command-line console selection and with per-driver USB serial operations rather than implementing adapter-specific I/O.

## Risks
A USB console is only available after the relevant USB serial port exists; setup fails if the device has not enumerated. The code constructs a minimal fake tty for termios setup, so driver callbacks must not require full tty behavior beyond termios fields. Console writes depend on the adapter driver's write path being safe in console contexts.

## Test/Build Signals
Build requires `CONFIG_USB_SERIAL=y` and `CONFIG_USB_SERIAL_CONSOLE=y`. Runtime signals include successful `console=ttyUSB0` setup after adapter enumeration, console output through the adapter, proper CR/LF behavior, and console unregistration on disconnect.
