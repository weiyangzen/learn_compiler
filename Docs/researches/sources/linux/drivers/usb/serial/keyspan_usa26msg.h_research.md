# Research: sources/linux/drivers/usb/serial/keyspan_usa26msg.h

## Purpose
This header defines the Keyspan USA26/USA28X async message protocol used by `keyspan.c`. It documents transmit and receive packet framing, RX error bits, port-control fields, port-status fields, and global control/status messages for devices using the `msg_usa26` format.

## Important APIs/Data Structures
- `struct keyspan_usa26_portControlMessage` is the host-to-device per-port configuration and command message. It carries baud clocking fields, LCR settings, CTS/XON flow control, RTS/DTR-equivalent outputs, prescaler, forwarding behavior, transmit/receive commands, break, flush, status request, and data-toggle reset.
- `struct keyspan_usa26_portStatusMessage` is the device-to-host status report with port number, modem input state, tx/rx enabled state, XOFF state, and control-response indication.
- `struct keyspan_usa26_globalControlMessage` and `struct keyspan_usa26_globalStatusMessage` handle global status sequencing.
- `USA_DATABITS_*`, `STOPBITS_*`, `USA_PARITY_*`, `PARITY_1`, and `PARITY_0` define LCR encoding. `RXERROR_OVERRUN`, `RXERROR_PARITY`, `RXERROR_FRAMING`, and `RXERROR_BREAK` define per-byte receive status bits.

## Control Flow
`keyspan_usa26_send_setup()` in `keyspan.c` fills `keyspan_usa26_portControlMessage` from cached tty state and submits it on the port control endpoint. Receive callbacks interpret data packets according to the documented first status byte: if bit `0x80` is clear, the remaining bytes are data with possible aggregate overrun; if set, bytes alternate status and data. Status callbacks cast endpoint payloads to `keyspan_usa26_portStatusMessage` and update modem-state cache.

## Dependencies
The header depends on Linux integer typedefs such as `u8` supplied before inclusion by `keyspan.c`. It is intentionally protocol-only and does not include kernel headers itself. Its definitions overlap names used by other Keyspan message headers, so it is included only in the monolithic `keyspan.c` context where one translation unit can share the macros.

## Integration Points
The direct integration point is `keyspan.c`'s `msg_usa26` branch, including USA18X-style products and USA67 receive-data reuse. LCR and RX error macros are consumed by setup and receive callbacks. The packet-format comments are part of the driver contract because data packets are not represented by C structs.

## Risks
- Struct layout is a wire protocol; field reordering, type widening, or padding-sensitive assumptions would break device communication.
- The shared macro names are duplicated across Keyspan protocol headers, so include order and compatible values matter.
- RX packet framing differs from USA28 and USA90 formats; using the wrong callback/message format would mis-handle data and errors.
- Comments note limitations in exact overrun localization and break handling, which affects tty error fidelity.

## Test/Build Signals
Build validation is that `keyspan.c` compiles with this header and can initialize `struct keyspan_usa26_portControlMessage` fields referenced by setup code. Runtime signals include successful open setup, baud/LCR/flow updates, status-response parsing, RX data with normal and error formats, break on/off commands, and data-toggle reset on open.
