# Research: sources/linux/drivers/tty/serial/apbuart.h

## Purpose

`apbuart.h` provides the register layout, firmware register descriptor, status/control bit definitions, and raw MMIO helper macros used by `apbuart.c` for GRLIB APBUART devices.

## Important APIs/data structures

- `UART_NR` defines support for eight APBUART instances.
- `struct grlib_apbuart_regs_map` describes the APBUART MMIO layout: data, status, control, and scaler registers.
- `struct amba_prom_registers` describes the firmware `reg` property consumed by `apbuart.c`, including physical address, size, IRQ, version, and user-defined fields.
- `UART_STATUS_*` constants define data-ready, TX empty, break, overrun, parity, framing, and aggregate error bits.
- `UART_CTRL_*` constants define receiver/transmitter enable, RX/TX interrupt enable, parity, flow control, and loopback bits.
- `APBBASE*`, `UART_GET_*`, and `UART_PUT_*` macros convert a `uart_port` membase into raw 32-bit register accesses.

## Control flow

This header has no runtime control flow of its own. It shapes control flow in `apbuart.c` by providing the predicates `UART_RX_DATA(status)` and `UART_TX_READY(status)`, which gate receive draining, transmit filling, console putchar waiting, FIFO flush, startup, and FIFO-size probing.

## Dependencies

It depends directly on `asm/io.h` for `__raw_readl()` and `__raw_writel()`. It assumes callers pass a `struct uart_port *` whose `membase` points to a `struct grlib_apbuart_regs_map`.

## Integration points

The header is included by `apbuart.c` and is the contract between that driver and APBUART hardware/firmware data. `struct amba_prom_registers` matches the driver’s direct `of_get_property(np, "reg", NULL)` use, while the register macros are used throughout the serial-core callbacks and console path.

## Risks

- The macros use raw I/O accessors without barriers or endianness conversion; this must match the platform’s APBUART bus semantics.
- `APBBASE(port)` assumes `membase` is already valid and typed for this register layout.
- Firmware `reg` parsing depends on `struct amba_prom_registers` matching the property encoding expected by the platform.
- Status and control bit values are shared with all driver logic; any incorrect constant affects RX/TX interrupt handling, error reporting, flow control, and baud programming.

## Test/build signals

The header is covered when `apbuart.c` builds. Compile signals include availability of `asm/io.h` raw accessors and no conflicts over `UART_NR`/bit names. Runtime validation comes indirectly from APBUART probe, scaler programming, status/error handling, FIFO probing, and console/TX readiness loops behaving correctly.
