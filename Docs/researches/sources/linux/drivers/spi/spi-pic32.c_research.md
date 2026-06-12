# Research: sources/linux/drivers/spi/spi-pic32.c

## Purpose

This file implements the Microchip PIC32 SPI controller as a standard SPI host. It supports interrupt-driven PIO transfers, optional DMA-engine transfers for larger full-duplex mappings, GPIO-managed chip select, 8/16/32-bit words, and per-message/per-transfer speed and word-size changes.

## Important APIs/data structures

- `struct pic32_spi_regs` represents the PIC32 register block with set/clear/invert aliases.
- `struct pic32_spi` stores mapped registers, DMA physical base, fault/RX/TX IRQs, FIFO depth, clock, SPI host, cached speed/mode/word size, DMA-prepared flag, transfer completion, PIO buffer cursors, transfer length, and selected FIFO read/write callbacks.
- `BUILD_SPI_FIFO_RW()` generates byte/word/dword FIFO drain/fill functions.
- `pic32_spi_set_word_size()` configures hardware word size, FIFO element count, FIFO callbacks, and DMA bus width.
- `pic32_spi_dma_transfer()` submits RX and TX DMA SG descriptors and completes on RX callback.
- `pic32_spi_one_transfer()` selects DMA or interrupt PIO, waits for completion, and handles timeout cleanup.

## Control flow

Probe allocates a SPI host, maps registers and IRQ resources, gets the `"mck0"` clock, initializes hardware, fills SPI controller callbacks and capabilities, tries to prepare optional DMA channels, initializes completion and cached mode, requests fault/RX/TX IRQs with `IRQ_NOAUTOEN`, registers the controller, and stores driver data.

Setup rejects devices without `max_speed_hz` and requires a CS GPIO because native PIC32 chip-select behavior can deassert when the TX FIFO empties during a transfer. Message preparation updates word size, baud divisor, and mode bits for the target device. Hardware prepare enables the controller, and unprepare disables it.

For each transfer, the driver applies transfer-specific word size and speed. If the SPI core has DMA-mapped both RX and TX SG lists, it submits DMA and waits for the RX completion callback. Otherwise it initializes PIO cursors, enables fault/RX/TX IRQs, lets TX IRQ fill FIFO and RX IRQ drain FIFO, and completes when RX reaches the end. Fault IRQ clears overflow/underrun bits and completes with message status `-EIO`. Timeout terminates DMA if it was issued.

Remove unregisters the controller, disables hardware, releases DMA channels, and drops the controller reference.

## Dependencies

The driver depends on platform resources, named IRQs `"fault"`, `"rx"`, and `"tx"`, clock management, GPIO descriptors for chip select, DMA engine channels named `"spi-rx"` and `"spi-tx"` when available, completions, IRQ APIs, and MMIO accessors. It relies on the SPI core for SG DMA mapping decisions.

## Integration points

The SPI controller exposes setup, cleanup, prepare/unprepare hardware, prepare/unprepare message, transfer_one, optional can_dma, mode 0/mode 3/CS-high support, one chip select, 8/16/32-bit word support, and `SPI_CONTROLLER_MUST_TX | SPI_CONTROLLER_MUST_RX`. OF compatible `"microchip,pic32mzda-spi"` binds the driver.

## Risks

The driver requires GPIO chip select; boards relying on native CS will fail setup. DMA is only used for transfers with both RX and TX SG entries, matching the must-TX/must-RX full-duplex model. PIO pointer arithmetic uses dummy `~0` writes and skips RX stores based on transfer length, so TX-only/RX-only behavior relies on the SPI core providing dummy buffers consistently. IRQs are manually enabled/disabled per transfer and must be balanced on faults and timeouts. Source-level anomalies visible near `pic32_err_stop()` should be checked by compilation.

## Test/build signals

Build signals include `module_platform_driver(pic32_spi_driver)`, OF device-table metadata, and module metadata. Runtime signals include missing CS GPIO setup failure, optional DMA warning/fallback, `-EPROBE_DEFER` on DMA channels, IRQ request failures, DMA submit errors, fault IRQ error logs, two-second transfer timeout logs, and SPI controller registration status.
