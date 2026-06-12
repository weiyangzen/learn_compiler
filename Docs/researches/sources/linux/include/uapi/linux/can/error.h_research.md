# Research: sources/linux/include/uapi/linux/can/error.h

## Purpose
This header defines SocketCAN error-frame class masks and payload byte meanings. It lets applications subscribe to and decode CAN controller, protocol, arbitration, transceiver, bus-off, restart, and error counter events.

## Important APIs/data structures
`CAN_ERR_DLC` fixes error frame length at 8 bytes. Top-level error classes include `CAN_ERR_TX_TIMEOUT`, `CAN_ERR_LOSTARB`, `CAN_ERR_CRTL`, `CAN_ERR_PROT`, `CAN_ERR_TRX`, `CAN_ERR_ACK`, `CAN_ERR_BUSOFF`, `CAN_ERR_BUSERROR`, `CAN_ERR_RESTARTED`, and `CAN_ERR_CNT`. Additional constants describe byte-specific payload encodings for lost arbitration, controller overflow/warning/passive/active states, protocol error kinds and locations, transceiver wiring faults, and standard warning/passive/bus-off thresholds.

## Control flow
There is no code. CAN drivers emit error frames with `CAN_ERR_FLAG` set and an error mask in the CAN ID; applications configure error masks and decode the 8-byte payload according to the active class bits.

## Dependencies
The header is standalone aside from the include guard; it is interpreted together with `linux/can.h`.

## Integration points
Raw CAN sockets use these constants for `CAN_RAW_ERR_FILTER` subscriptions. Diagnostic tools, network managers, and tests map controller state transitions to these masks and payload bytes.

## Risks
Multiple error class bits may be set at once, so payload bytes can carry several independent meanings. Bus error reporting can flood applications. The top bits of `canid_t` are flags from `can.h`, so masks must avoid mixing error class bits with frame format flags.

## Test/build signals
Runtime signals include enabling error reporting on vcan or hardware, injecting bus/error states, and verifying raw socket filters receive the expected classes and payload bytes. Compile signals are basic inclusion with `linux/can.h`.
