# Research: sources/linux/drivers/usb/serial/keyspan_usa67msg.h

## Purpose
This header defines the Keyspan USA67 message protocol used by `keyspan.c` for the USA49WG-generation four-port adapter format. It is close to the USA26/USA49 command style but has its own control/status structs and global status cadence constants.

## Important APIs/Data Structures
- `struct keyspan_usa67_portControlMessage` defines per-port host-to-device controls including port id, baud clocking and prescaler, LCR, CTS/XON flow control, RTS/DTR-equivalent outputs, forwarding, tx/rx on/off, break, flush, return status, and reset-data-toggle.
- `struct keyspan_usa67_portStatusMessage` reports port id, modem input pins, tx-off/XOFF, rx-enabled state, and control-response state.
- `struct keyspan_usa67_globalControlMessage`, `struct keyspan_usa67_globalStatusMessage`, and `struct keyspan_usa67_globalDebugMessage` define global endpoint traffic.
- The header defines LCR bit encodings, `RXERROR_*`, `MAX_DATA_LEN`, `STATUS_UPDATE_INTERVAL`, and `STATUS_RATION`.

## Control Flow
`keyspan_usa67_send_setup()` fills a `keyspan_usa67_portControlMessage` using `port->port_number`, tty cflag state, cached baud, flow control, break state, and modem outputs, then submits it on the global control URB. The driver reuses `usa26_indat_callback()` for USA67 data packets and uses `usa67_instat_callback()` plus `usa67_glocont_callback()` for status/control completions.

## Dependencies
The header requires kernel `u8` typedefs from the including source and is tied to `keyspan.c`'s message-format enum and callback table. It shares macro names with the other Keyspan protocol headers.

## Integration Points
The direct integration is the `msg_usa67` branch in `keyspan_send_setup()` and the product details that select this format. It bridges tty termios and modem-control APIs into the specific USA67 firmware wire message.

## Risks
- The port number is embedded in the control message and must match the usb-serial port index.
- The protocol shares names and concepts with USA26/USA49 but is not necessarily layout-compatible; copying fields across formats is risky.
- The control endpoint is shared, so resend and in-flight URB behavior affects multiple ports.
- Receive error reporting uses status/data interleaving and relies on callback logic outside the header.

## Test/Build Signals
Build validation is compilation of `keyspan.c` with all USA67 struct fields and constants referenced. Runtime signals include setup messages on open, close, baud/cflag changes, break control, DTR/RTS changes, RX data/error packets via the shared USA26 decoder, status updates, and global-control completion behavior.
