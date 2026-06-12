# Research: sources/linux/drivers/spi/spi-rspi.c

## Purpose

This file implements the Renesas SH/RZ RSPI and R-Car Gen2 QSPI controller family. It supports legacy RSPI, RZ RSPI, and QSPI variants through a small operations table, with PIO and optional DMA transfer paths.

## Important APIs and Data Structures

- `struct rspi_data` holds MMIO base, selected speed, controller pointer, wait queue, clock, command register image, IRQ numbers, variant operations, and flags for DMA callback and byte access.
- `struct spi_ops` abstracts variant setup, transfer callback, mode bits, divisors, controller flags, FIFO size, and native chip-select count.
- Variant instances are `rspi_ops`, `rspi_rz_ops`, and `qspi_ops`.
- Transfer helpers include `rspi_pio_transfer()`, `rspi_dma_transfer()`, `qspi_transfer_out_in()`, `qspi_transfer_out()`, and `qspi_transfer_in()`.

## Control Flow

Probe selects operations from OF match data or platform ID data, parses DT when present, maps registers, gets the clock, enables runtime PM, registers RX/TX or multiplexed IRQ handlers, requests optional DMA, and registers the SPI controller.

`rspi_prepare_message()` selects the slowest transfer speed in the message, builds `SPCMD`, configures polarity, phase, bit order, chip select, loopback, and variant registers, optionally sets up a QSPI sequencer for mixed single/dual/quad transfers, then enables the SPI function. Transfer callbacks choose DMA when available and long enough, otherwise use wait-queue-driven PIO. `rspi_unprepare_message()` disables the SPI function and resets the sequencer.

## Dependencies

The driver depends on clocks, platform devices, OF and reset controls, runtime PM, SPI core APIs, IRQs, wait queues, spinlocks, DMA engine, DMA mapping, and legacy `sh_dma` compatibility filtering.

## Integration Points

OF compatible strings select legacy `"renesas,rspi"`, `"renesas,rspi-rz"`, or `"renesas,qspi"`. Platform ID `"rspi"` maps to legacy operations. The controller supports GPIO descriptors, native chip selects, CPOL/CPHA, CS-high, LSB-first, loopback, and variant-specific dual/quad mode bits. System PM delegates to SPI controller suspend/resume.

## Risks

All transfers in a message are forced to a single effective bit rate, which may surprise callers that expect per-transfer speed changes. DMA temporarily disables IRQs because hardware DMA still needs interrupt-enable bits set. QSPI sequencer setup fails if a message needs more than four mode segments. DMA unavailable paths intentionally fall back to PIO, so performance depends on platform DMA wiring.

## Test and Build Signals

The file registers `renesas_spi` with `module_platform_driver(rspi_driver)`. Runtime signals include transmit/receive timeouts, DMA timeout, DMA fallback warnings, IRQ request failures, missing clock errors, reset deassert failures, and `"probed"`/`"DMA available"` informational messages.
