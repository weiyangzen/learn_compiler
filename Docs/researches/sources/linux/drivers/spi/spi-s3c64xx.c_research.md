# Research: sources/linux/drivers/spi/spi-s3c64xx.c

## Purpose

This file implements the Samsung S3C64xx/Exynos/GS101 SPI controller family. It supports multiple SoC variants, GPIO and native chip select behavior, polling/IRQ/DMA transfer paths, runtime/system PM, clock programming, FIFO-depth variation, and per-device feedback delay.

## Important APIs and Data Structures

- `struct s3c64xx_spi_port_config` captures SoC-specific FIFO masks/depth, TX-done bit, clock divider, high-speed support, CMU clocking, I/O clock presence, loopback support, 32-bit-only I/O, and quirks.
- `struct s3c64xx_spi_driver_data` is runtime state for registers, clocks, controller, platform data, locks, completion, transfer state, DMA channels, FIFO depth, and masks.
- `struct s3c64xx_spi_dma_data` stores DMA channel, cookie, and direction.
- Controller callbacks cover setup/cleanup, transfer hardware prepare/unprepare, message prepare, transfer, maximum transfer size, and DMA eligibility.

## Control Flow

Probe parses platform data or DT, selects port config, derives FIFO depth and masks, allocates a host, maps registers, configures optional GPIO, enables clocks, sets runtime PM, initializes hardware, requests IRQ, enables error IRQs, and registers the controller.

Setup validates and adjusts requested speeds and allocates DT controller data for feedback delay. `transfer_one()` reconfigures hardware when speed or bits-per-word change, selects DMA for FIFO-sized transfers when DMA channels exist, otherwise uses polling or IRQ-assisted PIO. Very large non-DMA transfers are split into FIFO-sized pieces. `s3c64xx_enable_datapath()` programs TX/RX channel enables, packet count, DMA bits, high-speed receive mode, and starts DMA or writes PIO data. Completion is handled by DMA callbacks or RX FIFO-ready IRQs.

## Dependencies

The driver depends on clocks, DMA engine, platform data, OF properties, SPI core APIs, GPIO descriptors, interrupts, completions, spinlocks, runtime PM, MMIO accessors, and Samsung-specific `spi-s3c64xx` platform data structures.

## Integration Points

OF compatible entries cover Samsung and Google/Tesla variants. Platform ID `"s3c6410-spi"` is also supported. DT properties include source clock selection, chip-select count, no-CS readback, DMA presence, FIFO depth, and child `controller-data` feedback delay. PM callbacks suspend/resume the SPI controller and reinitialize hardware after runtime resume.

## Risks

The driver contains several variant-dependent register layout paths, so incorrect compatible data can corrupt FIFO-level interpretation. Non-DMA large transfer splitting temporarily mutates `spi_transfer` length and buffer pointers, then restores them. DMA channels are requested/released around transfer hardware preparation rather than probe. The polling path depends on calculated transfer time and FIFO levels; inaccurate clocks can cause timeout or premature reads.

## Test and Build Signals

The module registers `s3c64xx-spi` via `module_platform_driver()`. Probe and runtime logs report missing platform data, invalid alias/platform ID, missing clocks, IRQ failures, controller registration failure, FIFO flush timeouts, DMA submission failures, I/O errors, DMA residues, and FIFO overrun/underrun interrupt errors.
