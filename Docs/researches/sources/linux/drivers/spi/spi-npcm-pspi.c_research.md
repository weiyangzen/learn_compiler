# Research: sources/linux/drivers/spi/spi-npcm-pspi.c

## Purpose

This file implements the Nuvoton NPCM peripheral SPI controller driver. It exposes a simple interrupt-driven SPI host supporting 8-bit and 16-bit word transfers, SPI modes 0-3, runtime parameter caching, and reset/clock setup through platform resources.

## Important APIs/Data Structures

`struct npcm_pspi` stores transfer completion, reset control, SPI host pointer, remaining TX/RX byte counters, MMIO base, cached mode/word size/speed, TX/RX buffer pointers, clock, and ID. Register helpers enable/disable interrupts and the SPI engine. Mode, transfer size, and baud rate are programmed by `npcm_pspi_set_mode()`, `npcm_pspi_set_transfer_size()`, and `npcm_pspi_set_baudrate()`.

The SPI core hooks are `npcm_pspi_transfer_one()`, `npcm_pspi_prepare_transfer_hardware()`, and `npcm_pspi_unprepare_transfer_hardware()`. Data movement is handled by `npcm_pspi_send()`, `npcm_pspi_recv()`, and IRQ handler `npcm_pspi_handler()`.

## Control Flow

Probe allocates a SPI host, maps registers, gets and enables the clock, gets IRQ and reset control, resets hardware, requests the IRQ, initializes transfer completion, calculates min/max speeds from clock divider limits, configures mode bits, word-size mask, transfer hooks, GPIO descriptor use, sets a default baud rate, and registers the controller.

Before a transfer, `npcm_pspi_setup_transfer()` stores buffers and byte counts, updates mode/word size/speed only when changed, and converts even-length 8-bit transfers into 16-bit transfers for efficiency. `transfer_one` reinitializes completion, enables the SPI engine, and waits up to two seconds.

The IRQ handler checks status, sends when not busy and TX bytes remain, drains received data when RBF is set, discards received bytes for pure TX, clocks dummy bytes for pure RX, disables the engine and completes the transfer when all requested bytes have been handled.

## Dependencies

The driver depends on SPI core host registration, platform devices, MMIO accessors, interrupts/completions, clocks, reset control, and GPIO descriptors. Headers for regmap/syscon are included but this file's data path does not use them.

## Integration Points

Device-tree compatibles are `nuvoton,npcm750-pspi` and `nuvoton,npcm845-pspi`. It exposes CPOL/CPHA modes, 8-bit and 16-bit words, automatic bus numbering, GPIO chip-select descriptors, and standard SPI transfer callbacks.

## Risks

The driver mutates `t->bits_per_word` to 16 for even-length 8-bit transfers, which assumes the SPI core and client tolerate that optimization. Baud divider calculation does not explicitly clamp in `npcm_pspi_set_baudrate()`, relying on host min/max and caller speed selection. Completion depends entirely on interrupts; missing TX/RX IRQ enable or an RBF/BSY sequencing issue yields a two-second timeout. The IRQ handler returns `IRQ_NONE` if buffers are absent, so zero-length or unusual transfers are not meaningful.

## Test/Build Signals

Build requires SPI, platform OF, clock, reset, and IRQ support. Runtime signals include successful hardware reset, IRQ request, controller registration, no `-ETIMEDOUT` from transfers, correct operation for TX-only and RX-only messages, expected 8/16-bit transfers, and working mode changes across SPI modes 0-3.
