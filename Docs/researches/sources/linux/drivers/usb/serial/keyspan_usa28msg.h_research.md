# Research: sources/linux/drivers/usb/serial/keyspan_usa28msg.h

## Purpose
This header defines the Keyspan USA28-family message format used by `keyspan.c` for USA18, USA19, and USA28-style devices. It describes parity-aware data packet framing plus port/global control and status messages.

## Important APIs/Data Structures
- `struct keyspan_usa28_portControlMessage` carries baud selection, parity flag, CTS/XON flow control, RTS/DTR, forwarding thresholds, break threshold, XON/XOFF characters, tx/rx on/off, flush, forced XOFF, break, status return, and data-toggle reset.
- `struct keyspan_usa28_portStatusMessage` reports port number, CTS/DSR/DCD/RI, tx-off and tx-XOFF state, lost-data count, rx enabled, break state, invalid RS-232 signals, and control-response state.
- `struct keyspan_usa28_globalControlMessage`, `struct keyspan_usa28_globalStatusMessage`, and `struct keyspan_usa28_globalDebugMessage` define non-port endpoint messages.
- `MAX_DATA_LEN`, `RX_PARITY_BIT`, `TX_PARITY_BIT`, and `STATUS_UPDATE_INTERVAL` define key data/status constants.

## Control Flow
`keyspan_usa28_send_setup()` fills `keyspan_usa28_portControlMessage` from tty settings, cached DTR/RTS, break state, and flow-control state. USA28 receive callbacks use the header comments to distinguish raw data from parity-interleaved data because the data messages are not C structs. Status callbacks parse `keyspan_usa28_portStatusMessage` to update modem state and hang up on carrier changes.

## Dependencies
The header requires `u8` from the including kernel source. It is consumed directly by `keyspan.c` and is coupled to the Keyspan firmware's endpoint packet size and parity conventions.

## Integration Points
The `msg_usa28` callback table and setup path in `keyspan.c` are the only in-tree consumers in this subset. Baud helper results are encoded into this message's `setBaudRate`, `baudLo`, and `baudHi` fields. TTY termios parity affects both setup fields and packet payload interpretation.

## Risks
- USA28 data framing changes when parity is enabled, cutting payload capacity and requiring alternating parity/data bytes.
- `setBaudRate` has special values for common high rates as well as divisor fields, so baud-code mistakes can break only specific speeds.
- Status and debug messages share endpoint space with global messages, so the port discriminator must be interpreted correctly.
- Shared macro names can collide semantically with other Keyspan message headers if definitions drift.

## Test/Build Signals
Build validation is successful compilation of `keyspan.c` with all fields used by USA28 setup and callbacks. Runtime signals include transmit/receive with and without parity, 115200/230400 special baud handling where supported, modem status updates, data-lost reporting, break status, and open reset-data-toggle behavior.
