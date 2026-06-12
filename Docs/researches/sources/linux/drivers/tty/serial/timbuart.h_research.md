# Research: sources/linux/drivers/tty/serial/timbuart.h

## Purpose
Defines the Timberdale FPGA UART register map, FIFO size, interrupt/status bits, combined RX/TX masks, and static tty major/minor values consumed by `timbuart.c`.

## Important APIs/Data Structures
There are no functions or C structures in this header. The important interface is the set of constants: register offsets such as `TIMBUART_RXFIFO`, `TIMBUART_TXFIFO`, `TIMBUART_IER`, `TIMBUART_IPR`, `TIMBUART_ISR`, `TIMBUART_CTRL`, and `TIMBUART_BAUDRATE`; control bits such as `TIMBUART_CTRL_RTS`, `TIMBUART_CTRL_CTS`, `TIMBUART_CTRL_FLSHTX`, and `TIMBUART_CTRL_FLSHRX`; interrupt/status bits such as `TXBF`, `TXBAE`, `CTS_DELTA`, `RXDP`, `RXBAF`, `RXBF`, `RXTT`, `RXBNAE`, and `TXBE`; and aggregate masks `RXFLAGS` and `TXFLAGS`.

## Control Flow
The header has no runtime flow. It shapes the driver's control flow by naming the MMIO locations and bits used to enable interrupts, acknowledge status, flush FIFOs, test TX-empty/TX-full/RX-data conditions, and program modem control.

## Dependencies
It is guarded by `_TIMBUART_H` and only uses preprocessor definitions. The values are interpreted by Linux MMIO byte/word accessors in `timbuart.c`, so register width and offset correctness are part of the implicit hardware contract.

## Integration Points
`TIMBUART_FIFO_SIZE` feeds `uart_port.fifosize`. `TIMBUART_MAJOR` and `TIMBUART_MINOR` feed the `uart_driver` registration. `RXFLAGS` and `TXFLAGS` are the shared masks for stop/start RX/TX, interrupt acknowledgement, and tasklet re-enable logic.

## Risks
The register map is entirely compile-time and has no validation. A mismatch with Timberdale FPGA register layout would affect every MMIO access. The combined masks are reused for both acknowledgement and enable decisions, so changing a bit definition has broad interrupt-path impact. The file comment says "GPIO driver" even though the constants are for UART, which is documentation drift.

## Test/Build Signals
Build validation is simple inclusion by `timbuart.c`. Runtime validation comes indirectly from correct RX/TX FIFO access, interrupt acknowledgement, RTS/CTS behavior, FIFO flushes, and the expected `ttyTU` major/minor registration.
