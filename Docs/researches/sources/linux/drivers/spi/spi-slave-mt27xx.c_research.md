# Research: sources/linux/drivers/spi/spi-slave-mt27xx.c

## Purpose
Provides a MediaTek SPI target/slave controller driver for MT2712 and MT8195-class hardware. It supports FIFO transfers for small messages, DMA transfers for larger ones, target aborts, mode setup, runtime PM, and variant-specific FIFO and receive requirements.

## Important APIs/data structures
`struct mtk_spi_slave` stores device/MMIO/clock state, the active transfer pointer, completion, abort flag, and variant data. `struct mtk_spi_compatible` describes `max_fifo_size` and `must_rx`; `mt2712_compat` and `mt8195_compat` are selected from the OF match table. SPI core callbacks include `mtk_spi_slave_prepare_message()`, `mtk_spi_slave_transfer_one()`, `mtk_spi_slave_setup()`, and `mtk_target_abort()`. FIFO and DMA paths are split into `mtk_spi_slave_fifo_transfer()` and `mtk_spi_slave_dma_transfer()`.

## Control flow
Probe allocates a target controller with `spi_alloc_target()`, selects variant data from the OF node, maps registers, requests the IRQ, acquires the `spi` clock, enables runtime PM, and registers the controller. Setup enables and masks DMA/data/reset-invalid interrupts, then disables transfer and DMA state. Message preparation writes CPHA, CPOL, MSB/LSB ordering, and endian bits into `SPIS_CFG_REG`. Each transfer resets hardware, records `cur_transfer`, and chooses FIFO when `len <= max_fifo_size` or DMA otherwise. The FIFO path preloads TX words and waits for completion; the IRQ drains RX FIFO data on data/reset completion. The DMA path maps TX/RX buffers, writes source/destination DMA addresses, enables DMA address mode and DMA triggers, and relies on IRQ completion to unmap and disable.

## Dependencies
Depends on SPI target-controller APIs, MediaTek-compatible platform devices, DMA mapping APIs, PM runtime, common clocks, IRQ completions, and MMIO accessors. It uses `spi_controller` target semantics rather than host-mode chip-select management.

## Integration points
Device-tree compatibles are `mediatek,mt2712-spi-slave` and `mediatek,mt8195-spi-slave`. MT8195 sets `SPI_CONTROLLER_MUST_RX`, making integration with SPI target protocol handlers depend on receive buffers. The controller's `target_abort` hook is used by SPI slave clients during removal or cancellation to complete blocked transfers.

## Risks
DMA address registers are written unconditionally from `xfer->tx_dma` and `xfer->rx_dma`; transfers with only one direction rely on unset DMA addresses being harmless. Completion wait is interruptible and returns `-EINTR` on signal or target abort, after which the driver resets and disables hardware. The IRQ handler returns `IRQ_NONE` on command-invalid status but still may have cleared interrupt status, which can complicate diagnostics. FIFO remainder handling packs partial words into 32-bit registers and must match hardware byte ordering.

## Test/build signals
Build signals include target-mode SPI support, DMA mapping, PM runtime, and OF matching. Runtime confidence comes from target-mode loopback or protocol-handler tests covering FIFO and DMA sizes, TX-only/RX-only/full-duplex cases, `spi_target_abort()` during an active wait, MT8195 must-RX behavior, and suspend/resume or runtime idle clock gating.
