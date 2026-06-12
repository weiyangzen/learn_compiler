# Research: sources/linux/drivers/usb/serial/keyspan_usa90msg.h

## Purpose
This header defines the Keyspan USA90/USA19HS message protocol. It covers high-speed port control, separate RX/TX flow-control fields, DMA/by-hand modes, status reporting, RX error counters, port-state bits, and modem-status-register bit definitions.

## Important APIs/Data Structures
- `struct keyspan_usa90_portControlMessage` carries baud clocking, LCR, RX/TX mode selection, TX/RX flow control, immediate XON/XOFF or character send, RTS/DTR outputs, forwarding threshold/timeout, tx ack setting, port enable, flush, break, loopback, RX flush/forward, cancel-XOFF, and return-status commands.
- `struct keyspan_usa90_portStatusMessage` reports MSR, CTS/DCD/DSR/RI, XOFF state, break state, overrun/parity/frame counters, port-state bits, message/char acknowledgements, and control-response state.
- `TXFLOW_*`, `RXFLOW_*`, `RXMODE_*`, `TXMODE_*`, `PORTSTATE_*`, `USA_MSR_*`, `RXERROR_*`, and LCR constants define the protocol bit fields.

## Control Flow
`keyspan_usa90_send_setup()` fills this control message for USA19HS-like devices. It selects DMA RX/TX modes for baud rates above 57600 and by-hand modes otherwise, sets flow-control fields from tty state, applies LCR changes only when cflag changes, and toggles `portEnabled`/`txBreak` for open, close, or intermediate updates. `usa90_indat_callback()` and `usa90_instat_callback()` parse data and `keyspan_usa90_portStatusMessage` reports.

## Dependencies
The header depends on `u8` from the including C file and is consumed by `keyspan.c`. It assumes endpoint buffers up to `MAX_DATA_LEN` and a firmware protocol capable of mode switching for high-speed rates.

## Integration Points
This header integrates with `msg_usa90` in the Keyspan callback table and setup dispatcher. It provides the constants that translate tty settings into high-speed firmware controls, especially DMA mode selection and TX CTS flow control.

## Risks
- Mode selection is coupled to baud rate; using by-hand mode at high speeds or DMA mode at unsupported speeds can affect throughput or correctness.
- TX and RX flow-control fields are independent; incomplete updates can leave firmware state inconsistent with tty state.
- The status struct contains counters and acknowledgements, not just booleans, so callback code must preserve meaning when updating tty/modem state.
- Some modem-status macros use historical names, including `USA_USA_MSR_RI`, which increases typo and interpretation risk.

## Test/Build Signals
Build validation is successful use by `keyspan.c` of USA90 structs and constants. Runtime signals include USA19HS open/close, baud changes across the 57600 threshold, RX/TX mode changes, CTS flow-control behavior, status report parsing, break toggling, DTR/RTS control, and receive error counter handling.
