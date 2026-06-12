# Research: sources/linux/drivers/usb/serial/whiteheat.h

## Purpose
This header defines the command and reply protocol used by the WhiteHEAT USB serial firmware. It is the shared contract consumed by `whiteheat.c` when constructing commands, parsing firmware replies, configuring UART attributes, and interpreting modem or hardware status.

## Important APIs/Data Structures
The primary API is a set of numeric firmware command constants: open, close, setup port, set RTS/DTR/break, status, purge, get DTR/RTS, get hardware info, report TX done, event, echo, test, command complete, and command failure.

Command payload structures include `struct whiteheat_simple`, `struct whiteheat_port_settings`, `struct whiteheat_set_rdb`, `struct whiteheat_dump`, `struct whiteheat_purge`, `struct whiteheat_echo`, and `struct whiteheat_test`. Reply structures include `struct whiteheat_status_info`, `struct whiteheat_dr_info`, `struct whiteheat_hw_info`, `struct whiteheat_event_info`, and `struct whiteheat_test_info`.

The setup constants encode parity, software flow control, hardware flow control, purge direction, memory dump type, and built-in diagnostic tests. `struct whiteheat_port_settings` is packed and contains port number, little-endian baud rate, data bits, stop bits, parity, software-flow bytes, hardware-flow mask, and local-loopback selection.

## Control Flow
This header has no executable control flow. Its definitions guide `whiteheat.c` control flow by deciding which command number is placed in byte zero of command messages and which payload layout follows. Replies similarly use the first byte to distinguish command completion, failure, asynchronous events, and command-specific response data.

## Dependencies
The header depends on Linux integer types such as `__u8`, `__u16`, and `__le32`. It is guarded by `__LINUX_USB_SERIAL_WHITEHEAT_H` and does not include additional headers itself, so consumers must provide the needed type definitions.

## Integration Points
The most direct integration point is the WhiteHEAT firmware interface in `whiteheat.c`. The hardware-info structure is used during attach to log firmware revision. The port-settings structure is filled from TTY termios values. The modem and status structures define the shape of control responses and unsolicited firmware events.

## Risks
The protocol layouts must match firmware exactly. Packed layout, little-endian baud encoding, and one-based port numbering are all contract-sensitive. Some protocol capabilities are defined but not actively used by the driver, such as dump, echo, and test commands, so changes there may not receive runtime coverage from normal serial use.

## Test/Build Signals
The header is validated mainly by compiling `whiteheat.c` and by runtime command success. High-signal checks include successful firmware version retrieval, correct termios programming, modem signal round trips through `GET_DTR_RTS`, and no malformed command failures from the firmware.
