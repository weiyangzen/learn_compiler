# Research: sources/linux/drivers/usb/serial/belkin_sa.h

## Purpose
This header centralizes USB IDs, vendor request numbers, encoding helpers, flow-control bits, and status-register masks for the Belkin SA USB serial driver.

## Important APIs/Data Structures
- USB ID macros cover Belkin, old Belkin, Peracom, GoHubs, HandyLink, and Belkin dockstation devices.
- Request macros define commands such as `BELKIN_SA_SET_BAUDRATE_REQUEST`, `BELKIN_SA_SET_DTR_REQUEST`, `BELKIN_SA_SET_RTS_REQUEST`, `BELKIN_SA_SET_BREAK_REQUEST`, and `BELKIN_SA_SET_FLOW_CTRL_REQUEST`.
- Encoding macros include `BELKIN_SA_BAUD()`, `BELKIN_SA_STOP_BITS()`, and `BELKIN_SA_DATA_BITS()`.
- LSR and MSR masks describe interrupt-packet status bytes.

## Control Flow
The header has no executable control flow. `belkin_sa.c` uses these constants to build vendor control requests and decode interrupt status packets.

## Dependencies
The header depends only on inclusion by the Belkin driver and the USB/tty constants used alongside its macros. It has include guards to prevent repeated inclusion.

## Integration Points
It is the protocol contract between the C driver and the adapter firmware. Device IDs feed the driver's USB match table; request and bit definitions feed termios, modem-control, break, and line-status handling.

## Risks
Some request definitions are intentionally disabled under `WHEN_I_LEARN_THIS`, documenting unknown reset/status commands. The comments indicate some flow-control semantics are guessed, so callers should treat unsupported combinations cautiously.

## Test/Build Signals
Build signal is successful compilation of `belkin_sa.c` with this header. Runtime validation is indirect: each macro must produce correct control requests and status decoding for the supported adapters.
