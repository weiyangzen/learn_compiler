# Research: sources/linux/drivers/usb/serial/empeg.c

## Purpose

`empeg.c` implements a small USB serial driver for the Empeg Mark I/II car player (`0x084f:0x0001`). The driver exposes one serial port with a larger bulk-out buffer and applies the fixed tty settings expected by the device.

Unlike the more complex USB serial drivers in this directory, this file mostly binds a known USB ID to the generic USB serial data path and adds device-specific startup and termios initialization.

## Important APIs and Data Structures

- `id_table` matches `EMPEG_VENDOR_ID` and `EMPEG_PRODUCT_ID`.
- `empeg_device` is the single `usb_serial_driver`. It sets `.num_ports = 1`, `.bulk_out_size = 256`, generic throttle/unthrottle callbacks, `.attach = empeg_startup`, and `.init_termios = empeg_init_termios`.
- `empeg_startup()` validates the active USB configuration value and calls `usb_reset_configuration()`.
- `empeg_init_termios()` forces tty defaults appropriate for the player: raw-style input/output/local flags, 8 data bits, no parity, and 115200 baud.

## Control Flow

Module registration is through `module_usb_serial_driver(serial_drivers, id_table)`. During probe/attach, the USB serial core invokes `empeg_startup()`. The function rejects devices whose active configuration is not configuration 1, then resets the USB configuration so endpoints are in the expected state before normal serial operation continues.

When a tty is initialized for the port, `empeg_init_termios()` clears canonical processing, echo, signal generation, special input translations, output post-processing, parity, character-size state, and the old baud bits. It then selects `CS8` and encodes both input and output speeds as 115200.

Data transfer, read/write buffering, open/close, and most tty operations are inherited from the USB serial core's generic behavior.

## Dependencies

This file depends on the USB serial core, the tty termios API, USB device/configuration APIs, and generic USB serial throttle/unthrottle helpers. It does not use local headers or local helper modules.

The code assumes the Empeg device supports the generic USB serial bulk endpoint behavior after configuration reset and that 115200 baud is the only useful serial speed.

## Integration Points

- USB matching is via the module device table for `0x084f:0x0001`.
- The USB serial core owns the actual port lifecycle, buffering, reads, and writes.
- The tty layer receives fixed defaults through `.init_termios`.
- Device initialization integrates through `.attach`, which is earlier than normal tty open.

## Risks

- `empeg_startup()` assumes active configuration 1. Devices exposing a different but compatible configuration would be rejected.
- `usb_reset_configuration()` can disturb interfaces if the device shape changes or if other claims existed, though this driver expects a dedicated serial device.
- Termios changes after initialization are not specially constrained here; comments state the device effectively only supports 115200, but the driver does not implement a custom `.set_termios` to reject later changes.
- The driver has very limited device-specific error recovery beyond the configuration reset.

## Test and Build Signals

Build coverage requires USB serial support and this driver enabled. The important compile signals are that `struct usb_serial_driver` callbacks match current USB serial APIs and that termios flag manipulation uses available tty macros.

Runtime signals include matching the Empeg USB ID, successful configuration reset during attach, creation of one ttyUSB port, default `stty` showing 115200 8-bit raw-style settings, and successful generic USB serial read/write traffic to the player.
