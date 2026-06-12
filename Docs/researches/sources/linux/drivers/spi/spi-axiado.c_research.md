# Research: sources/linux/drivers/spi/spi-axiado.c

## Purpose
This file implements the Axiado AX3000 SPI host controller driver, including normal SPI transfers and a `spi-mem` execution path for flash-style operations. It initializes the Digital Blocks SPI IP, manages chip select, FIFO setup, interrupts, clocks, runtime PM, and platform-driver registration for `axiado,ax3000-spi`.

## Important APIs/Data Structures
The driver exposes a `struct platform_driver` through `module_platform_driver(ax_spi_driver)`. SPI core integration is through `spi_controller` callbacks: `prepare_transfer_hardware`, `prepare_message`, `transfer_one`, `unprepare_transfer_hardware`, and `set_cs`. Flash integration is through `struct spi_controller_mem_ops ax_spi_mem_ops` with `ax_spi_mem_exec_op` and `ax_spi_mem_adjust_op_size`. The private `struct ax_spi` from `spi-axiado.h` stores register base, clocks, FIFO state, current TX/RX buffers, byte counters, and buffered 32-bit RX FIFO words.

## Control Flow
`ax_spi_probe` allocates a host controller, maps registers, gets and enables `pclk` and `ref` clocks, enables runtime PM, reads `num-cs`, detects FIFO depth, initializes hardware, requests the IRQ, fills controller callbacks, and registers the SPI controller. Normal transfers start in `ax_transfer_one`: stale RX FIFO data and interrupt flags are cleared, transfer buffers and discard/copy counters are initialized, the TX FIFO is filled, host transfer is started, and MTC/RFF interrupts are enabled. `ax_spi_irq` handles message-transfer-complete and RX-threshold events, drains received bytes through `ax_spi_process_rx_and_finalize`, refills TX if needed, and calls `spi_finalize_current_transfer`. `spi-mem` operations build opcode/address/dummy/data bytes in the FIFO, start the controller, busy-wait for FIFO progress, discard protocol bytes on reads, copy returned data, and deassert CS.

## Dependencies
The file depends on Linux platform, clock, GPIO descriptor, interrupt, I/O accessor, runtime PM, SPI, and SPI memory APIs. Register offsets and bit definitions come from `spi-axiado.h`. The code uses `readl_relaxed`, `writel_relaxed`, `writeb_relaxed`, `devm_platform_ioremap_resource`, `devm_request_irq`, `devm_clk_get`, `clk_prepare_enable`, and runtime PM helpers.

## Integration Points
Device tree supplies the compatible string, register resource, IRQ, clocks named `pclk` and `ref`, and optional `num-cs`. The SPI core calls the controller callbacks for queued messages, while SPI memory clients call `mem_ops` for flash reads/writes. Chip-select selection is programmed into `AX_SPI_CR2`; the controller also advertises GPIO descriptor support and 8-bit words only.

## Risks
RX FIFO handling is sensitive because the hardware FIFO is 32-bit while SPI transfers are byte-oriented; stale buffered bytes or incorrect discard counts can corrupt the next transfer. `ax_spi_config_clock_mode` writes the computed mode and then writes `0x03` to `CR1`, which may override CPOL/CPHA programming. `ax_spi_mem_exec_op` pushes the whole protocol/data sequence into the FIFO and relies on `adjust_op_size`; incorrect overhead calculation can overflow the FIFO or produce zero-length payloads. Interrupt finalization depends on `rx_copy_remaining` and `rx_discard` reaching zero, so TX-only and RX-only corner cases need attention.

## Test/Build Signals
Build signals include successful compilation of the platform driver with `spi-axiado.h`, no unresolved SPI memory callbacks, and no warnings around pointer casts or size types. Runtime signals include successful probe, clock enable and runtime PM transitions, IRQ delivery, clean transfer completion, RX FIFO drain warnings staying absent, and `spi-mem` reads returning correct data across command/address/dummy combinations.
