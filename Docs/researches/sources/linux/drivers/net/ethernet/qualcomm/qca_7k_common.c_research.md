# Research: sources/linux/drivers/net/ethernet/qualcomm/qca_7k_common.c

## Purpose
This file implements the shared QCA7K Ethernet framing format used over serial transports. It creates headers/footers and decodes incoming byte streams with a finite-state machine into Ethernet frames.

## Important APIs/Data Structures
- `qcafrm_create_header()` writes four `0xAA` bytes, little-endian payload length, and two reserved bytes.
- `qcafrm_create_footer()` writes two `0x55` bytes.
- `qcafrm_fsm_decode()` consumes one received byte at a time and returns gather/error/frame-complete status.
- `struct qcafrm_handle` and `enum qcafrm_state` are declared in `qca_7k_common.h`.

## Control Flow
Header/footer helpers validate the output buffer and return the number of bytes written. The decoder advances through optional SPI hardware length bytes, four header bytes, two length bytes, two reserved bytes, payload bytes, and two footer bytes. Invalid header, length, or footer resets the FSM to its initial state and returns an error code. A complete frame returns the payload length.

## Dependencies
The file depends on Linux module/export infrastructure and `qca_7k_common.h` for state definitions and constants.

## Integration Points
`qca_spi.c` initializes the FSM for SPI, where hardware length bytes precede the QCA frame. `qca_uart.c` initializes it for UART, starting directly at the QCA header. Both transports use the same header/footer helpers for TX framing and `qcafrm_fsm_decode()` for RX.

## Risks
The FSM stores the expected payload length temporarily in `handle->offset`, so misuse of the handle across concurrent streams would corrupt decoding. It trusts callers to provide a buffer large enough for the configured MTU and uses `buf_len` to reject oversized frames. Header noise generates `QCAFRM_NOHEAD` frequently by design; callers must not treat every instance as a hard error.

## Test/Build Signals
Build signal is exported symbols resolving for SPI/UART modules. Runtime signals include successful frame decode over both SPI and UART, RX error counters increasing on invalid tails/lengths, and no buffer overruns when MTU-sized VLAN frames are received.
