# Research: sources/linux/drivers/spi/spi-dw-dma.c

## Purpose
`spi-dw-dma.c` supplies the DMA backend for the Synopsys DesignWare SPI core. It is not a standalone controller driver; it plugs into `struct dw_spi` through `struct dw_spi_dma_ops` and lets the shared DW SPI core offload eligible transfers to DMA engine channels. It supports a generic DT/ACPI channel lookup path and an Intel Medfield-specific PCI DMA channel discovery path.

## Important APIs/Data Structures
The key exported entry points are `dw_spi_dma_setup_mfld()` and `dw_spi_dma_setup_generic()`, both assigning a static `dw_spi_dma_ops` table to `dws->dma_ops`. The implementation uses `struct dma_chan`, `struct dma_slave_config`, `struct dma_async_tx_descriptor`, `struct scatterlist`, and `struct completion`. `dws->dma_chan_busy` tracks TX and RX completion bits, while `dws->rxburst`, `dws->txburst`, `dws->dma_sg_burst`, and `dws->dma_addr_widths` cache DMA capability choices. The conversion helper `dw_spi_dma_convert_width()` maps DW transfer byte width to DMA bus width.

## Control Flow
Initialization requests RX/TX channels, stores them on the SPI controller, reads DMA capabilities, and programs DW DMA burst thresholds. Transfer setup validates that a TX buffer exists, configures DMA slave addresses at the DW data register, enables DW DMA handshakes, unmasks FIFO error interrupts, reinitializes the completion, and swaps the transfer handler to `dw_spi_dma_transfer_handler()`.

`dw_spi_dma_transfer()` chooses between submitting full scatterlists at once and a one-segment-at-a-time workaround. The segmented path virtually splits mismatched TX/RX SG lists so a TX DMA interrupt cannot advance too far ahead of RX DMA and overflow the hardware RX FIFO. RX is issued before TX, then the driver waits on `dma_completion`, clears DMACR, and finally drains/polls TX and RX FIFO completion conditions.

## Dependencies
This file depends on Linux DMA engine APIs, PCI helpers for Medfield, the SPI core, and `spi-dw.h` register definitions and `dw_spi_check_status()`. The code is conditional through `CONFIG_SPI_DW_DMA` declarations in the header.

## Integration Points
MMIO and PCI DW glue drivers call the setup helpers, while the common DW SPI core invokes `dma_init`, `dma_setup`, `can_dma`, `dma_transfer`, and `dma_stop` through `dws->dma_ops`. It also populates `ctlr->dma_rx` and `ctlr->dma_tx` for SPI core DMA mapping support.

## Risks
The implementation is sensitive to DMA controller SG capabilities, completion ordering, and FIFO overrun behavior. `can_dma()` rejects short transfers and unsupported bus widths, but setup still requires a TX buffer even for reads, so callers must provide the expected dummy TX path. Timeout math depends on `effective_speed_hz`; an invalid or very low speed would make completion behavior unreliable. The one-by-one SG workaround assumes `max_sg_burst` and DMA segment sizes are accurately reported.

## Test/Build Signals
Build coverage requires `CONFIG_SPI_DW_DMA` plus DMA engine support. Runtime signals include successful channel request logs, absence of `"DMA transaction timed out"`, `"Tx hanged up"`, `"Rx hanged up"`, and no DW status errors from the shared interrupt path. Meaningful tests need full-duplex DMA transfers with multi-entry SG lists, TX-only DMA, short transfers that fall back to PIO, and controller removal while channels are idle.
