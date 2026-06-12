# Research: sources/linux/drivers/spi/spi-uniphier.c

## Purpose
This file implements the Socionext UniPhier SCSSI SPI controller driver. It registers a single-chip-select SPI host that can execute transfers through polling, IRQ-driven FIFO service, or DMAEngine depending on transfer size and available DMA channels.

## Important APIs/Data Structures
`struct uniphier_spi_priv` stores the MMIO base, DMA bus address, clock, controller pointer, completion, current error, TX/RX byte counters and buffers, DMA busy bits, and cached mode/bits/speed parameters. Register definitions cover SSI control, clock, word-size, frame, status, interrupt, FIFO, TX, and RX registers.

Core callbacks are `uniphier_spi_set_cs()`, `uniphier_spi_transfer_one()`, `uniphier_spi_prepare_transfer_hardware()`, `uniphier_spi_unprepare_transfer_hardware()`, `uniphier_spi_handle_err()`, and `uniphier_spi_can_dma()`. Helper paths include `uniphier_spi_transfer_one_poll()`, `uniphier_spi_transfer_one_irq()`, and `uniphier_spi_transfer_one_dma()`.

## Control Flow
Probe allocates a `spi_controller`, maps the MMIO resource while saving the physical address for DMA, enables the peripheral clock, requests the IRQ, initializes a completion, computes min/max SPI rates from the clock divider limits, requests optional `tx` and `rx` DMA channels, records their burst limits, and registers the controller.

For each transfer, `uniphier_spi_setup_transfer()` caches the caller buffers and byte counters, updates SPI mode, word size, and baud divider only when changed, then resets FIFOs. `uniphier_spi_transfer_one()` ignores zero-length transfers, uses DMA when the controller has suitable channels and the transfer exceeds FIFO depth, otherwise chooses polling for short transfers and IRQ mode for longer transfers.

The polling path repeatedly fills TX FIFO and drains RX FIFO with a bounded 200 microsecond wait, falling back to IRQ mode if polling times out. The IRQ path fills the FIFO, enables receive-complete and overrun interrupts, waits up to `SSI_TIMEOUT_MS`, and returns the captured error. The DMA path programs RX/TX slave configs against `SSI_RXDR`/`SSI_TXDR`, submits SG descriptors with callbacks, enables FIFO request interrupts, and finalizes the SPI transfer when both sides have completed.

## Dependencies
The driver depends on platform/OF binding, clocks, IRQs, MMIO, SPI core transfer callbacks, DMAEngine channels named `tx` and `rx`, scatter-gather mappings prepared by the SPI core, completions, atomics, and unaligned little-endian helpers for 8/16/32-bit words.

## Integration Points
It binds to the `socionext,uniphier-scssi` compatible. The controller advertises SPI modes CPOL/CPHA/CS_HIGH/LSB_FIRST, 1 to 32 bits per word, one chip select, `SPI_CONTROLLER_MUST_RX`, and `SPI_CONTROLLER_MUST_TX`. DMA support integrates through the standard `host->dma_tx`, `host->dma_rx`, `can_dma`, and `max_dma_len` controller fields.

## Risks
The transfer engine relies on cached configuration state, so any missed invalidation could leave stale mode, word size, or speed in hardware. DMA callbacks finalize the current transfer based on atomic busy bits; error handling must terminate both channels and clear request interrupts. The polling loop falls back to IRQ mode after a small timeout, which is correct for long transfers but makes timing behavior hardware-clock dependent. Overrun or unexpected RX/TX count mismatches are converted to `-EIO`.

## Test/Build Signals
Build coverage needs SPI, platform, clock, IRQ, and DMAEngine support. Runtime testing should cover probing with and without DMA channels, all supported SPI modes, 8/16/32-bit transfers, short polling transfers, longer IRQ transfers, DMA transfers larger than FIFO depth, RX overrun handling, `handle_err` cleanup, and clean channel release on remove.
