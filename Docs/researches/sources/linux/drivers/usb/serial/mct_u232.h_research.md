# Research: sources/linux/drivers/usb/serial/mct_u232.h

## Purpose
This header defines vendor ids, product ids, USB request ids, register encodings, and reverse-engineering notes for the MCT U232 USB-RS232 driver. It maps the adapter protocol to UART-like baud, line-control, modem-control, modem-status, and line-status concepts.

## Important APIs/Data Structures
- `MCT_U232_*_VID` and `MCT_U232_*_PID` identify original MCT, Sitecom, D-Link, and Belkin-compatible devices.
- `MCT_U232_SET_REQUEST_TYPE` and `MCT_U232_GET_REQUEST_TYPE` define vendor control transfer directions.
- Request ids and sizes cover get modem status, get/set line control, set baud rate, set modem control, unknown post-baud request, and CTS-gating request.
- LCR macros encode break, parity, data bits, and stop bits.
- MCR macros encode DTR/RTS state. MSR and LSR macros define current and delta modem/status bits.
- The header declares `mct_u232_calculate_baud_rate()` and includes a long reverse-engineered protocol description.

## Control Flow
`mct_u232.c` uses product ids to select baud encoding, request ids to send/receive control messages, LCR constants to construct line settings and break state, MCR constants to set DTR/RTS, and MSR constants to update `TIOCM_*` and async counters. The CTS request is sent after baud changes to reflect hardware flow-control state.

## Dependencies
The header assumes usb-serial and tty types are available in the including C file for the static function declaration. Its constants are protocol-level and do not include kernel headers directly.

## Integration Points
The header integrates exclusively with `mct_u232.c` in this subset. It is the device-protocol contract for Linux tty termios, modem-control, and status operations.

## Risks
- The header declares a `static` function implemented in the C file, which is unusual for a header and tightly couples it to a single translation unit.
- Reverse-engineered notes mention variant behavior where some adapters use a one-byte baud code despite the documented four-byte request.
- `MCT_U232_LSR_OE` is defined twice, which is harmless but signals historical maintenance risk.
- Request 11 is explicitly unknown and request 12 is experimentally inferred, so behavior may vary across firmware.

## Test/Build Signals
Build validation is successful inclusion by `mct_u232.c` with all constants and the baud helper declaration matching. Runtime signals include correct binding for all ids, successful vendor requests for baud/LCR/MCR/MSR, CTS gating after baud changes, proper DTR/RTS mapping, and MSR/LSR bit observations matching physical modem-line and error conditions.
