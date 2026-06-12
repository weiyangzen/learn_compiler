# Research: sources/linux/arch/powerpc/include/asm/hvsi.h

## Purpose
Defines the HVSI packet protocol and per-port library state used for IBM service-processor serial communication on PowerPC. It sits above raw character transport and below tty/HVC consumers.

## Important APIs/Data Structures
- Packet headers and verbs are defined by `VS_*` and `VSV_*` constants.
- `struct hvsi_header`, `struct hvsi_data`, `struct hvsi_control`, `struct hvsi_query`, and `struct hvsi_query_response` model the protocol frames.
- `struct hvsi_priv` stores input-buffer state, sequence numbers, modem-control status, tty association, transport callbacks, and terminal number.
- Library entry points include `hvsilib_init()`, `hvsilib_open()`, `hvsilib_close()`, `hvsilib_read_mctrl()`, `hvsilib_write_mctrl()`, `hvsilib_establish()`, `hvsilib_get_chars()`, and `hvsilib_put_chars()`.

## Control Flow
- A transport-specific frontend initializes `hvsi_priv` with get/put callbacks.
- Open and establish paths negotiate the HVSI protocol and sequence-number state.
- Character I/O moves through the packet parser/formatter, which uses `inbuf`, packet headers, and modem-control updates to handle framing and control messages.

## Dependencies
- Depends on tty and HVC infrastructure plus an underlying character transport, often hypervisor console calls.
- Uses atomic sequence tracking and big-endian fields for protocol serialization.

## Integration Points
- HVC drivers use the library to convert raw hypervisor character channels into a structured serial/tty connection.
- Modem-control reads and writes integrate with tty line discipline expectations.

## Risks
- Packet framing, sequence handling, and mixed data/control traffic make the protocol state machine easy to break.
- Input buffering is finite, so malformed or unexpected packets can stress edge cases.

## Test/Build Signals
- Build coverage is reasonable where HVSI console support is enabled.
- Runtime validation should exercise protocol establishment, control-query handling, and sustained tty traffic.
