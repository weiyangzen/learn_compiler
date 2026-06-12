# Research: sources/linux/drivers/tty/serial/serial-tegra.c

## Purpose
`serial-tegra.c` is the high-speed UART platform driver for NVIDIA Tegra SoCs. It registers `ttyTHS` ports, supports PIO and DMA RX/TX, programs Tegra-specific FIFO/baud/flow-control behavior, handles SoC capability differences, and integrates suspend/resume with serial core.

## Important APIs/Data Structures
- `struct tegra_uart_chip_data` captures SoC quirks: FIFO status behavior, FIFO reset method, clock divider support, FIFO enable status, max port count, DMA burst size, and baud error tolerance.
- `struct tegra_uart_port` wraps `uart_port` with clock/reset handles, register shadows, baud state, RX/TX DMA channels and buffers, DMA cookies/descriptors, PIO/DMA mode flags, modem interrupt flag, and baud tolerance table.
- `tegra_uart_ops` implements UART callbacks for TX/RX control, modem control, buffer flushing, startup/shutdown, termios, break, and type/resource hooks.
- OF match table selects chip data for Tegra20, Tegra30, Tegra186, and Tegra194.

## Control Flow
- Module init scans a matching DT node to size `tegra_uart_driver.nr`, registers the UART driver, then registers the platform driver.
- Probe matches chip data, parses DT alias and optional DMA/baud properties, maps registers, obtains clock/reset/IRQ, initializes `uart_port`, and calls `uart_add_one_port()`.
- Startup allocates TX/RX DMA channels unless the DT lacks corresponding `dma-names`, initializes hardware, then requests the IRQ.
- Hardware init enables clock, resets controller, configures FIFO trigger/DMA mode, sets default 115200 8N1, starts RX state, and enables RX/status/EORD interrupts as appropriate.
- TX chooses PIO for small or unaligned chunks and DMA for larger aligned chunks. DMA completion advances the xmit FIFO and starts the next transfer.
- RX uses DMA when available, terminating/pushing partial buffers on timeout/EORD, then drains remaining bytes through PIO. PIO mode directly drains FIFO in interrupt context.
- Termios changes stop RX flow, temporarily disable interrupts, program parity/word/stop bits, set baud through clock/divisor logic, configure CTS/RTS flow control, update timeout, and restore interrupts.

## Dependencies
- Uses platform/OF APIs, serial core, clk, reset controller, DMAengine, MMIO, tty flip buffer, IRQ, and PM sleep helpers.
- Serial core supplies UART registration, tty buffering/accounting, PM suspend/resume wrappers, and termios utilities.

## Integration Points
- DT properties include `serial` aliases, `dma-names`, `nvidia,enable-modem-interrupt`, and `nvidia,adjust-baud-rates`.
- DMA request names are `"rx"` and `"tx"`; absence selects PIO for that direction.
- Suspend/resume delegates to `uart_suspend_port()` and `uart_resume_port()`.
- Hardware flow control is managed through MCR shadow bits for RTS and CTS enable.

## Risks
- DMA and PIO paths share state under the UART port lock; incorrect `tx_in_progress`/`rx_dma_active` transitions can lose bytes or stall transfers.
- FIFO reset has SoC-specific ordering and wait requirements; wrong chip data can trigger data loss.
- Baud programming with clock source dividers enforces tolerance windows; malformed `nvidia,adjust-baud-rates` can influence selected rates.
- Shutdown calls hardware deinit before `free_irq()`, so IRQ synchronization assumptions depend on serial core and device quiescence.
- `tegra_uart_parse_dt()` requires a `serial` alias; missing aliases fail probe.

## Test/Build Signals
- Build with Tegra serial and DMAengine support; optional PM sleep paths compile with `CONFIG_PM_SLEEP`.
- Runtime signals include `ttyTHS*` creation, DMA channel allocation or PIO fallback messages, RX timeout/EORD handling, TX DMA completion, baud tolerance logging/errors, and suspend/resume through serial core.
