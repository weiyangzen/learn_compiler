# Research: sources/linux/include/linux/serial_bcm63xx.h

## Purpose
This header defines register offsets and bit masks for Broadcom BCM63xx UART hardware.

## Important APIs/Data Structures
It contains register offsets for control, baud, misc control, external input, interrupt, and FIFO registers: `UART_CTL_REG`, `UART_BAUD_REG`, `UART_MCTL_REG`, `UART_EXTINP_REG`, `UART_IR_REG`, and `UART_FIFO_REG`. It defines shift and mask constants for RX timeout, FIFO reset, stop bits, bits per symbol, break, parity, loopback, RX/TX enable, baud generator, modem outputs, FIFO thresholds/fill levels, external modem inputs, interrupt status/masks, and FIFO data/error bits.

## Control Flow
BCM63xx serial drivers use these constants to compose register values, configure line settings, enable RX/TX, reset FIFOs, set modem-control outputs, interpret external input interrupts, and read FIFO data plus error flags.

## Dependencies
The header has no explicit includes and only defines preprocessor constants. It assumes the including driver supplies register I/O helpers and integer types as needed.

## Integration Points
It integrates the BCM63xx UART driver with the hardware register map and the broader serial core that consumes driver behavior.

## Risks
Bit definitions must match hardware documentation. Notably, TX parity enable and TX parity even share shift value `18` in this header, so driver code must follow the hardware semantics rather than infer independent bits. Incorrect masks can corrupt line control or interrupt handling.

## Test/Build Signals
Build signals are BCM63xx UART driver compilation. Runtime signals include correct baud generation, line settings, FIFO operation, modem input interrupts, RX error reporting, and TX/RX enable behavior on BCM63xx hardware.
