# Research: sources/linux/drivers/usb/serial/io_ti.h

## Purpose
This header defines the TI UMP command, memory, UART, DMA, and interrupt protocol constants used by the Edgeport TI USB serial driver. It is the driver-facing contract for programming UMP UART ports through vendor control requests and decoding UMP interrupt packets.

## Important APIs and Data Structures
The header exports address-space IDs for XDATA and two I2C types, UART base addresses for ports 1 and 2, UART line-status masks, UART character size/parity/stop-bit encodings, UMP configuration flag masks, DMA transfer mode/timeout masks, purge-direction masks, UMP port numbering, and command IDs such as `UMPC_SET_CONFIG`, `UMPC_OPEN_PORT`, `UMPC_CLOSE_PORT`, `UMPC_START_PORT`, `UMPC_PURGE_PORT`, `UMPC_MEMORY_READ`, and `UMPC_MEMORY_WRITE`.

`struct out_endpoint_desc_block` describes the UMP outbound DMA endpoint descriptor block that `io_ti.c` reads to decide whether TX data remains in the device. `struct ump_uart_config` is the serialized UART configuration sent by `UMPC_SET_CONFIG`, carrying baud divisor, flags, data bits, parity, stop bits, XON/XOFF characters, and UART mode. `struct ump_interrupt` is the two-byte interrupt packet layout. The macros `TIUMP_GET_PORT_FROM_CODE()` and `TIUMP_GET_FUNC_FROM_CODE()` decode interrupt packet function and port fields, while `TIUMP_INTERRUPT_CODE_LSR` and `TIUMP_INTERRUPT_CODE_MSR` identify line-status and modem-status reports.

## Control Flow
This header has no executable control flow. Its values drive `io_ti.c` flows: termios conversion fills `struct ump_uart_config` with character, parity, stop, flow-control, and UART mode constants; open/close and flow-control operations send the UMP command IDs through vendor requests; purge calls combine `UMP_PORT_DIR_OUT` and `UMP_PORT_DIR_IN`; TX-empty checks read `struct out_endpoint_desc_block` and the UART LSR; interrupt callbacks decode packet code bytes with the interrupt macros before dispatching to LSR or MSR handling.

## Dependencies
The header depends on Linux integer types and on UART bit definitions such as `LSR_PAR_ERR`, `LSR_FRM_ERR`, and `LSR_BREAK` that are supplied by `io_16654.h` before this header is used in `io_ti.c`. It does not include those dependencies directly, so include order matters for `UMP_UART_LSR_DATA_MASK`.

## Integration Points
`io_ti.c` is the direct consumer, and it serializes these structures over USB control transfers to TI UMP firmware. The constants must match the device firmware protocol; changing any command ID, bit position, or structure layout would affect firmware compatibility. The interrupt decoding macros integrate the UMP interrupt endpoint with Linux tty modem-status and line-status accounting.

## Risks
The header intentionally mirrors firmware ABI, so any drift from TI/Edgeport firmware expectations can break port open, UART configuration, memory access, or interrupt decoding. `UMP_DMA_MODE_CONTINOUS` appears with that spelling and must remain compatible with existing source use. Because `struct ump_uart_config` contains multi-byte fields, callers must apply the byte order required by firmware before sending it. Include-order coupling to `io_16654.h` is a maintenance risk if the header is reused elsewhere.

## Test and Build Signals
Build signals are primarily compile-time: `io_ti.c` should compile with all command and structure references resolved. Runtime signals include successful `UMPC_SET_CONFIG` programming, valid open/start/purge/close command behavior, correct LSR/MSR interrupt decoding, and accurate TX-empty checks using the DMA descriptor addresses and UART LSR offsets defined here.
