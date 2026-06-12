# Research: sources/linux/drivers/usb/serial/ftdi_sio.c

## Purpose

`ftdi_sio.c` implements the main Linux USB serial driver for FTDI USB serial converters. It supports legacy SIO devices, FT232/FT2232/FT4232 families, high-speed variants, HP/HA variants, and FT-X devices. The driver translates tty operations to FTDI vendor requests, decodes FTDI status-prefixed receive packets, handles many product quirks, exposes latency/event sysfs controls, and optionally registers CBUS GPIOs.

Product ID definitions are supplied by included FTDI ID headers, while protocol constants are defined in `ftdi_sio.h`.

## Important APIs and Data Structures

- `enum ftdi_chip_type` classifies supported FTDI silicon and drives baud, channel, GPIO, and latency behavior.
- `struct ftdi_private` stores chip type, baud base, custom divisor state, last data-control value, async flags, modem-output cache, previous modem status, transmit-empty state, FTDI channel number, forced-baud/RTSCTS quirks, latency, max packet size, config lock, and optional GPIO state.
- `struct ftdi_quirk` allows ID-table entries to run a probe filter or port setup callback.
- Baud helpers (`ftdi_232am_baud_*`, `ftdi_232bm_baud_*`, `ftdi_2232h_baud_*`, `get_ftdi_divisor()`) encode FTDI-specific divisors for different chip generations.
- `update_mctrl()` sends FTDI modem-control requests for DTR/RTS.
- `change_speed()`, `ftdi_set_termios()`, and `ftdi_break_ctl()` program baud, data bits, parity, stop bits, flow control, and break.
- `ftdi_process_packet()` and `ftdi_process_read_urb()` decode FTDI receive packets that begin with modem and line status bytes.
- `ftdi_prepare_write_buffer()` formats SIO writes with length headers and uses generic FIFO output for newer chips.
- Optional GPIO functions use CBUS bitbang mode and EEPROM reads to expose configured CBUS pins through gpiolib.

## Control Flow

The module registers one USB serial driver, `ftdi_sio`, with one tty port per interface. `ftdi_probe()` runs any ID-specific quirk filter and stores quirk data in serial-private state. Some quirks reject interfaces reserved for JTAG or vendor-specific functions.

`ftdi_port_probe()` allocates `struct ftdi_private`, applies quirk port setup, determines chip type from `bcdDevice` and interface number, chooses packet size from endpoint descriptors, reads or defaults the latency timer, writes the latency setting, and optionally initializes CBUS GPIO support.

Open resets the FTDI port through `FTDI_SIO_RESET`, applies tty termios, and then delegates data-path startup to `usb_serial_generic_open()`. DTR/RTS is managed by `.dtr_rts` and termios B0 transitions. Flow control is programmed through `FTDI_SIO_SET_FLOW_CTRL`.

Termios changes first apply forced-baud or forced-RTSCTS quirks, reject unsupported CS6 by restoring an earlier character size, then send `FTDI_SIO_SET_DATA` for framing and `FTDI_SIO_SET_BAUDRATE` for speed. It then programs hardware RTS/CTS, XON/XOFF, or disabled flow control.

Read URBs are split by `priv->max_packet_size`. Each FTDI packet's first status byte updates modem counters and DCD notifications when bits change; the second status byte updates transmit-empty and receive error handling. Payload bytes after the first two status bytes are inserted into the tty flip buffer with normal, parity, frame, break, or overrun flags.

Write buffering uses USB serial core FIFOs. Legacy SIO writes require a length/control byte at the start of each packet chunk; newer devices transmit raw FIFO bytes.

## Dependencies

This file depends on USB serial core APIs, USB control messages, tty termios and modem APIs, tty flip buffers, user-copy helpers for ioctl, Linux async serial flags, capability checks, mutexes, kfifo-backed generic serial writes, and optional gpiolib.

It depends directly on `ftdi_sio.h` for FTDI vendor request numbers, bit encodings, SIO baud constants, status bits, and CBUS/EEPROM constants. It also depends on FTDI USB ID definitions included elsewhere in the source file.

## Integration Points

- USB matching integrates through a large combined ID table and per-ID `driver_info` quirks.
- The tty layer integrates through `.open`, `.dtr_rts`, `.process_read_urb`, `.prepare_write_buffer`, `.tiocmget`, `.tiocmset`, `.tiocmiwait`, `.get_icount`, `.ioctl`, `.get_serial`, `.set_serial`, `.set_termios`, `.break_ctl`, and `.tx_empty`.
- Sysfs integration exposes `latency_timer` and write-only `event_char`, with visibility depending on chip type.
- Optional gpiolib integration exposes FT232H, FT232R, and FT-X CBUS pins that are configured as GPIO in EEPROM.
- Product-specific integration filters out JTAG-only interfaces and applies forced baud/flow behavior for devices such as USB-UIRT and HE-TIRA1.

## Risks

- Chip-type detection is based largely on `bcdDevice` and interface number, including compatibility heuristics for malformed descriptors. Misclassification affects baud divisors and channel indexes.
- The receive path must process status prefixes for every max-packet chunk; changing packet-size handling can corrupt payload or modem-status accounting.
- `last_dtr_rts` has a FIXME about locking, so concurrent modem-control operations can race in theory.
- Deprecated `ASYNC_SPD_*` custom divisor support remains for compatibility and can produce surprising baud behavior.
- GPIO mode switches CBUS pins into bitbang mode and cannot recover prior pin states from the device; removal attempts to reset mode only after GPIO use.
- Product quirks can intentionally reject interfaces. ID-table changes must preserve non-UART interface filtering for JTAG and similar adapters.

## Test and Build Signals

Build coverage should include configurations with and without `CONFIG_GPIOLIB`. Important compiler signals include callback signatures, sysfs attribute groups, GPIO chip API use, and FTDI header constants.

Runtime tests should cover representative SIO, FT232R/FT-X, multi-interface FT2232/FT4232, and high-speed devices; baud programming across low and high rates; B0 DTR/RTS behavior; RTS/CTS and XON/XOFF flow control; receive packets containing only status, normal payload, break, parity, frame, and overrun flags; `TIOCMGET/TIOCMSET/TIOCSERGETLSR`; latency sysfs reads/writes; event-char writes; quirk-filtered interfaces; and CBUS GPIO registration on devices with suitable EEPROM configuration.
