# Research: sources/linux/drivers/spi/spi-sh.c

## Purpose

This file implements the older SuperH SPI bus controller. It provides a platform SPI host with two chip selects, interrupt-assisted wait queues, FIFO reset/control helpers, and separate send and receive paths for byte-oriented transfers.

## Important APIs and Data Structures

- `struct spi_sh_data` stores the MMIO base, IRQ, SPI host pointer, cached CR1 interrupt status, wait queue, and register access width.
- Register helpers abstract 8-bit and 32-bit MMIO layouts based on resource flags.
- `spi_sh_transfer_one_message()` is the main controller callback and dispatches each transfer to `spi_sh_send()` and/or `spi_sh_receive()`.

## Control Flow

Probe validates the memory resource and IRQ, allocates a host, determines 8-bit or 32-bit register width from resource flags, maps registers, initializes the wait queue, requests the IRQ, fills setup/transfer/cleanup callbacks, and registers the controller.

Setup resets CR1/CR3 state, clears FIFO, and selects a fixed 1/8 clock divisor. Send asserts SPI operation, writes FIFO-sized chunks until TX FIFO fills or data is exhausted, waits on TX-buffer-empty interrupts for additional chunks, and handles write-protect abort. Receive sets requested byte count, asserts operation, waits for write-buffer empty, waits for receive-buffer-full interrupts on FIFO-sized chunks, reads bytes, and updates CR3/FIFO state to deassert CS after receive.

## Dependencies

The driver depends on platform devices, SPI core APIs, IRQs, wait queues, delays, MMIO accessors, and memory-resource width flags. It does not use DMA, runtime PM, or OF match data.

## Integration Points

The platform driver name is `"sh_spi"` and the module alias is `"platform:sh_spi"`. The SPI controller exposes two chip selects, platform-device bus numbering, setup, cleanup, and message-level transfer handling.

## Risks

The transfer model is byte-oriented and split into separate TX and RX operations, so simultaneous full-duplex semantics are limited. Error handling in `spi_sh_transfer_one_message()` calls `spi_finalize_current_message()` and then may call the message completion callback directly if present, which could risk double completion depending on SPI core expectations. Fixed timeouts and fixed 1/8 clock setup limit adaptability. Only 8-bit and 32-bit register mappings are accepted.

## Test and Build Signals

The file registers through `module_platform_driver(spi_sh_driver)`. Probe errors cover invalid resource, invalid register width, IRQ acquisition/request failure, MMIO mapping failure, and controller registration failure. Runtime errors include send/receive timeouts and write-protect abort returning `-EIO`.
