# Research: sources/linux/drivers/tty/serial/sprd_serial.c

## Purpose

`sprd_serial.c` implements the Spreadtrum/Unisoc SoC UART driver. It exposes up to eight `ttyS` ports, supports interrupt-driven PIO RX/TX, optional DMA for TX and RX, hardware flow control, loopback control through modem-control flags, serial console, earlycon, console polling, clock setup from device-tree clocks, and suspend/resume through serial core.

## Important APIs/Data Structures

- Register definitions describe TX/RX data, line status, FIFO counts, interrupt enable/clear/status, line control, control registers, FIFO thresholds, and clock divider registers.
- `struct sprd_uart_dma` stores one DMA channel, coherent or mapped buffer information, cookie, transfer length, and enable state.
- `struct sprd_uart_data` abstracts timeout interrupt differences between `sc9836` and `sc9632` variants.
- `struct sprd_uart_port` embeds `struct uart_port` and adds a device name, enable clock, TX/RX DMA state, RX DMA position/tail pointers, and variant data.
- `serial_sprd_ops` is the `uart_ops` table.
- `sprd_uart_driver` is registered lazily when the first port probes and unregistered after the last port is removed.
- `sprd_port[UART_NR_MAX]` and `sprd_ports_num` track active ports and console lookup state.

## Control Flow

Probe obtains the `serial` OF alias, allocates a port, initializes the embedded `uart_port`, configures clocks through `sprd_clk_init()`, maps the MMIO resource, loads match data, gets the IRQ, preallocates an RX DMA buffer, registers the UART driver if this is the first port, stores the port in the global table, and calls `uart_add_one_port()`.

Startup programs FIFO thresholds, drains stale RX/TX state, disables and clears interrupts, requests DMA channels if available, starts RX DMA when possible, requests the shared IRQ, configures timeout and hardware-flow-control threshold bits, then enables break and timeout interrupts plus RX-full interrupts when RX DMA is unavailable. Shutdown releases DMA, disables and clears interrupts, and frees the devm IRQ.

The interrupt handler reads `SPRD_IMSR`, clears variant-specific timeout and break bits, calls `sprd_rx()` for RX-full, break, or timeout events, and calls `sprd_tx()` for TX-empty events. PIO RX loops while FIFO count is nonzero, reads line status and data, handles break/parity/frame/overrun reporting, honors SysRq, inserts characters, and pushes the flip buffer. PIO TX uses `uart_port_tx_limited()` with the TX-empty threshold.

DMA TX maps a linear slice of the tty xmit FIFO, configures a slave transfer to `SPRD_TXD`, advances the xmit FIFO in the completion callback, wakes writers, and chains the next transfer if data remains. DMA RX uses a coherent buffer, tracks residue/position on timeout/interrupt/completion, inserts received strings into the tty buffer, and restarts the RX transfer.

Termios computes a divider from `uartclk / baud`, configures word length, stop bits, parity, read/ignore masks, hardware RTS/CTS bits, divider registers, line control, and timeout/flow-control defaults.

## Dependencies

The driver depends on serial core, tty flip buffers, platform/OF APIs, clock APIs, DMA engine, Spreadtrum DMA flags from `linux/dma/sprd-dma.h`, MMIO helpers, IRQ APIs, and console/earlycon infrastructure. Supported compatibles are `sprd,sc9836-uart` and `sprd,sc9632-uart`.

## Integration Points

Device-tree integration uses `of_alias_get_id()`, three clock names (`uart`, `source`, `enable`), optional DMA channel names `tx` and `rx`, one MMIO resource, one IRQ, and OF match data for timeout bits. Serial-core integration is through `sprd_uart_driver` and `serial_sprd_ops`. Console integration uses the global `sprd_port[]` table and `OF_EARLYCON_DECLARE()` for `sprd,sc9836-uart`.

## Risks

DMA handling is the highest-risk area: TX uses mapped xmit FIFO slices while RX uses coherent buffers and residue arithmetic, so off-by-one or residue interpretation errors can corrupt accounting or duplicate/drop data. The driver lazily registers/unregisters the global UART driver based on `sprd_ports_num`, so probe/remove error paths must keep the counter and port table consistent. Clock initialization falls back to a default source clock in some cases to preserve console operation, which can produce baud error if the fallback is wrong. Hardware-flow-control bits are written from termios without separate pinctrl handling in this file, so board configuration must match the requested mode.

## Test/Build Signals

Build with `CONFIG_SERIAL_SPRD`, `CONFIG_SERIAL_SPRD_CONSOLE`, and `CONFIG_CONSOLE_POLL`, with DMA engine support enabled. Runtime tests should cover first-port driver registration, multiple-port probe/remove, IRQ-driven RX/TX without DMA, TX and RX DMA paths, fallback when DMA channels are absent, break/parity/frame/overrun reporting, hardware flow control, loopback via `TIOCM_LOOP`, earlycon output, console output, and suspend/resume clock gating.
