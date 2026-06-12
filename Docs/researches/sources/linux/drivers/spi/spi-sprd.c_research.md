# Research: sources/linux/drivers/spi/spi-sprd.c

## Purpose
Implements a generic Spreadtrum SPI host controller for `sprd,sc9860-spi`. It supports PIO and DMA transfers, 8/16/32-bit FIFO accesses, 3-wire mode, dual TX line mode, configurable word delay, runtime PM, and software chip-select control.

## Important APIs/data structures
`struct sprd_spi` stores MMIO/clock/IRQ state, current transfer mode and lengths, DMA state, buffers, and function pointers for width-specific FIFO access. `struct sprd_spi_dma` tracks RX/TX channels, DMA bus width, fragment length, and RX length. SPI hooks are `sprd_spi_chipselect()`, `sprd_spi_transfer_one()`, and `sprd_spi_can_dma()`. Key helpers include `sprd_spi_setup_transfer()`, `sprd_spi_txrx_bufs()`, `sprd_spi_dma_txrx_bufs()`, `sprd_spi_init_hw()`, and `sprd_spi_handle_irq()`.

## Control flow
Probe allocates the host, maps registers and physical base, initializes clocks and IRQ, requests optional DMA channels, enables runtime PM, and registers the controller. For each transfer, setup records buffers, configures CPOL/CPHA and mode bits, clamps and programs word delay, resets FIFOs, configures 3-wire or dual-line mode, computes clock divisor, selects access width based on bits-per-word, sets TX/RX mode bits, and chooses a special receive-only trigger helper when needed. PIO transfers split into FIFO-sized chunks, write or request TX/RX, poll TX/RX completion bits, read RX data, and idle the controller. DMA transfers enable end interrupts, configure TX and/or RX DMA slave SG transfers, program hardware lengths, enable controller DMA, wait for completion, finish any RX tail that did not fit the fragment multiple, disable DMA/interrupts, and idle.

## Dependencies
Depends on SPI host APIs, platform/OF probing, clocks, DMAEngine plus Spreadtrum DMA flags, runtime PM, IRQ completions, and MMIO polling. The DMA path depends on named channels `rx_chn` and `tx_chn` and treats DMA absence as a nonfatal fallback except for probe deferral.

## Integration points
Binds to `sprd,sc9860-spi`. The controller advertises `SPI_CPOL`, `SPI_CPHA`, `SPI_3WIRE`, and `SPI_TX_DUAL`, uses GPIO descriptors for chip selects, and uses runtime PM around transfers through `auto_runtime_pm`. The SPI core uses `can_dma()` to route larger transfers through DMA.

## Risks
`sctlr->max_speed_hz` is set before `sprd_spi_clk_init()` populates `src_clk`, so the stored maximum can be zero or stale unless later framework behavior overrides it. DMA RX length is rounded to a fragment multiple for large transfers and the IRQ handler manually reads the residual tail, which is sensitive to buffer pointer arithmetic. The word-delay API rejects delays not expressed in SCK units. Polling timeouts are calculated from FIFO transfer time and can be too short if hardware inserts extra delays beyond the modeled interval.

## Test/build signals
Build signals include DMAEngine, Spreadtrum DMA definitions, PM runtime, and OF. Runtime validation should cover PIO and DMA thresholds, 8/16/32-bit words, TX-only/RX-only/full-duplex transfers, 3-wire and dual-TX modes, runtime suspend/resume with DMA channel release/reacquire, and interrupt completion including residual RX DMA tail handling.
