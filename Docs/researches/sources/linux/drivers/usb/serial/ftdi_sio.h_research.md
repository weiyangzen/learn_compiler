# Research: sources/linux/drivers/usb/serial/ftdi_sio.h

## Purpose

`ftdi_sio.h` defines the FTDI USB serial protocol constants used by `ftdi_sio.c`. It documents vendor request numbers, request types, control values, baud divisor encodings, modem-control bits, flow-control bits, latency/event/error character commands, bitbang/GPIO commands, EEPROM reads, descriptor expectations, and receive/transmit status byte layouts.

The header is not a standalone driver; it is the protocol contract consumed by the FTDI USB serial implementation.

## Important APIs and Data Structures

- Command numbers include `FTDI_SIO_RESET`, `FTDI_SIO_MODEM_CTRL`, `FTDI_SIO_SET_FLOW_CTRL`, `FTDI_SIO_SET_BAUD_RATE`, `FTDI_SIO_SET_DATA`, `FTDI_SIO_GET_MODEM_STATUS`, latency commands, bitmode, pin read, and EEPROM read.
- Channel constants `CHANNEL_A` through `CHANNEL_D` encode multi-interface FTDI port indexes.
- Reset constants define reset, RX purge, and TX purge values.
- `enum ftdi_sio_baudrate` lists legacy SIO encoded baud constants from 300 through 115200.
- Data-format constants encode parity, stop bits, and break for `FTDI_SIO_SET_DATA`.
- Modem-control constants encode DTR and RTS state plus enable masks.
- Flow-control constants encode disabled, RTS/CTS, DTR/DSR, and XON/XOFF modes.
- Latency, event-character, bitmode, read-pins, and EEPROM request constants support sysfs and optional GPIO behavior.
- Receive status masks `FTDI_RS0_*` and `FTDI_RS_*` define modem and line status bits prepended to bulk-in packets.

## Control Flow

There is no executable control flow in this header. Its constants are used by `ftdi_sio.c` to construct USB control transfers and decode USB bulk packets.

Typical usage flow is: reset or configure with a vendor OUT request, use `wValue` and `wIndex` encodings from this header, then parse incoming bulk data using the documented first two status bytes before delivering payload to tty.

## Dependencies

The header assumes standard kernel integer and bit-operation context from its includer but defines only preprocessor constants and one enum. Its comments refer to FTDI protocol documentation and USB descriptor structure, but there are no direct includes.

`ftdi_sio.c` is the primary consumer and depends on the exact bit positions defined here for correctness.

## Integration Points

- USB control-message integration: request numbers and request types are passed to `usb_control_msg()` and `usb_control_msg_recv()`.
- Tty integration: parity, stop-bit, break, modem, and flow-control definitions map tty termios/modem flags into FTDI-specific `wValue` and `wIndex` fields.
- Receive-path integration: `FTDI_RS0_*` and `FTDI_RS_*` status bits drive line counters, DCD changes, transmit-empty checks, and tty error flags.
- GPIO integration: bitmode, read-pins, EEPROM, and CBUS mux constants support the optional CBUS gpiochip implementation.

## Risks

- These constants encode hardware protocol values. Incorrect edits would silently break USB control transfers or receive decoding.
- The legacy SIO baud enum is not a real baud-rate value; it is an encoded selector. Confusing it with numeric speed would misprogram old devices.
- Multi-port channel constants are combined into `wIndex`; using the wrong channel can configure a different FTDI interface.
- Comments document several special cases and historical quirks in divisor encoding. Simplifying them without matching `ftdi_sio.c` would break baud-rate programming.
- GPIO-related EEPROM constants vary by chip family and are only meaningful with the matching parsing logic in the C file.

## Test and Build Signals

Build signals are indirect: `ftdi_sio.c` must compile and link with this header, including all request names and status masks. Since the file is constants-only, runtime validation comes from FTDI driver tests.

Useful runtime signals include successful reset, baud changes, data-format changes, modem-control toggles, flow-control mode selection, latency reads/writes, event-character writes, modem status reads, receive packet error decoding, and CBUS GPIO operations on supported devices.
