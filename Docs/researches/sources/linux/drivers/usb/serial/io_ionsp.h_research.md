# Research: sources/linux/drivers/usb/serial/io_ionsp.h

## Purpose
This header defines the I/O Networks Serial Protocol, the multiplexing protocol used between the host Edgeport driver and Edgeport firmware. It specifies how per-port data, host commands, device status, flow control, open/close/chase operations, break control, and interrupt-pipe credit notifications are encoded.

## Important APIs and Data Structures
`struct int_status_pkt` describes the interrupt endpoint packet: a little-endian `RxBytesAvail` count followed by per-port `TxCredits[MAX_RS232_PORTS]`. Header constants define two-byte data headers and command/status headers, with helper macros such as `IS_CMD_STAT_HDR()`, `IOSP_GET_HDR_PORT()`, `IOSP_GET_HDR_DATA_LEN()`, `IOSP_GET_STATUS_CODE()`, `IOSP_BUILD_DATA_HDR1()`, `IOSP_BUILD_DATA_HDR2()`, and `IOSP_BUILD_CMD_HDR1()`. Command macros include `IOSP_WRITE_UART_REG()`, `IOSP_EXT_CMD`, extended command IDs such as `IOSP_CMD_OPEN_PORT`, `IOSP_CMD_CLOSE_PORT`, `IOSP_CMD_CHASE_PORT`, flow-control setters, XON/XOFF setters, RX check, and break set/clear. Builder macros `MAKE_CMD_WRITE_REG()` and `MAKE_CMD_EXT_CMD()` append encoded commands into caller-provided buffers. Status definitions include LSR, MSR, LSR-with-data, extended status, open response, chase response, RX-check response, and helpers to classify status lengths.

## Control Flow
There is no direct runtime control flow, but the protocol layout dictates `io_edgeport.c` control flow. Host writes build IOSP data headers or command headers before bulk-out submission. Device bulk-in parsing reads header byte one and two, decides whether the message is data or status, optionally reads a third status byte, and dispatches to data delivery or status handling. Interrupt packets update device-wide read demand and per-port transmit credits.

## Dependencies
The header depends on `MAX_RS232_PORTS` from `io_edgeport.h` and Linux fixed-width integer types. It also depends semantically on UART register definitions from `io_16654.h` for register-write commands, although the register values are not included directly here.

## Integration Points
`io_edgeport.c` uses IOSP macros to encode outgoing data and commands, decode incoming data/status headers, calculate data lengths and target ports, process open responses into initial TX credits, handle chase responses during close and break operations, and configure software/hardware flow control from tty termios settings.

## Risks
The comments emphasize that these definitions must stay synchronized with peripheral firmware. Any mismatch in bit packing can route data to the wrong tty port, compute the wrong payload length, lose TX-credit accounting, or misinterpret status as data. The protocol supports only three port-number bits and a 12-bit data length, so callers must respect `MAX_RS232_PORTS` and `IOSP_MAX_DATA_LENGTH`. Several documented flow-control features are marked not implemented by firmware, so enabling them blindly would create false expectations.

## Test and Build Signals
Build signals are macro expansion and include compatibility with `io_edgeport.c`. Runtime validation includes correct parsing of interrupt credit packets, successful `OPEN_PORT` response handling, data delivery to the intended port, TX-credit-limited writes, termios-driven flow-control commands, XON/XOFF character programming before enabling XON/XOFF flow control, chase responses during close/break, and RX/line/modem status accounting.
