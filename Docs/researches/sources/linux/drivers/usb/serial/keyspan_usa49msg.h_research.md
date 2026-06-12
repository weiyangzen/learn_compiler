# Research: sources/linux/drivers/usb/serial/keyspan_usa49msg.h

## Purpose
This header defines the Keyspan USA49W four-port async message protocol. It supplies the global-control endpoint message shape used to address individual ports, port status definitions, RX error bits, and timing constants for USA49-format devices.

## Important APIs/Data Structures
- `struct keyspan_usa49_portControlMessage` is a host-to-device message sent on the global control endpoint. It starts with `portNumber`, then includes baud, LCR, flow control, RTS/DTR-equivalent outputs, prescaler, forwarding, tx/rx on/off, break, flush, enable/disable, status, and data-toggle commands.
- `struct keyspan_usa49_globalControlMessage` requests global status and carries reset-status sequencing.
- `struct keyspan_usa49_portStatusMessage` reports per-port modem inputs and tx/rx state.
- `struct keyspan_usa49_globalStatusMessage` and `struct keyspan_usa49_globalDebugMessage` describe non-port status/debug payloads.
- LCR macros, `RXERROR_*`, `MAX_DATA_LEN`, `STATUS_UPDATE_INTERVAL`, and `STATUS_RATION` are used by the setup and callback code.

## Control Flow
`keyspan_usa49_send_setup()` in `keyspan.c` writes a `keyspan_usa49_portControlMessage` into either a global-control URB or a control endpoint path for the USA49WG variant. The `portNumber` field selects which physical port is affected. `usa49_instat_callback()` parses `keyspan_usa49_portStatusMessage` reports, while `usa49_indat_callback()` and `usa49wg_indat_callback()` decode receive payloads using the documented status-byte framing.

## Dependencies
The header depends on `u8` and on the including driver to provide USB endpoint handling. It is protocol data for `keyspan.c`; it has no standalone compilation unit.

## Integration Points
It integrates with the `msg_usa49` callback table, the four-port `keyspan_4port_device`, and the product descriptors for USA49W, USA49WLC, and USA49WG. The global-control endpoint design means per-port tty operations share one device-level control path.

## Risks
- All per-port control messages share a global endpoint, so in-flight control-message contention can affect independent tty ports.
- Port addressing is explicit in the message; an incorrect `portNumber` can change settings on the wrong serial port.
- USA49WG has a special control endpoint path, increasing variant-specific test burden.
- RX error framing follows the USA26-style status/data scheme and must not be confused with USA28 parity framing.

## Test/Build Signals
Build validation is successful `keyspan.c` compilation using `keyspan_usa49_portControlMessage` and status structs. Runtime signals include four-port open/close, independent termios and modem-control updates per port, global-control URB resend behavior, normal/error RX packets, USA49WG global data handling, and status-driven DCD hangups.
