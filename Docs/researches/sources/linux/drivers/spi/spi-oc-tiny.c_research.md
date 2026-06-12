# Research: sources/linux/drivers/spi/spi-oc-tiny.c

## Purpose

This file implements a SPI host driver for the OpenCores tiny SPI controller. It uses the Linux `spi_bitbang` framework to provide controller setup and byte-oriented transfer callbacks, supporting either interrupt-driven transfers when an IRQ is available or tight polling when no IRQ is provided.

## Important APIs/data structures

- `struct tiny_spi` embeds `struct spi_bitbang` first, followed by transfer completion, MMIO base, optional IRQ, clock/baud configuration, cached mode/speed state, and active transfer cursors.
- Register offsets include RX data, TX data, status, control, and baud registers.
- Status bits `TINY_SPI_STATUS_TXE` and `TINY_SPI_STATUS_TXR` drive the polling and interrupt transfer state machine.
- `tiny_spi_setup()` caches per-device mode and baud.
- `tiny_spi_setup_transfer()` writes transfer-specific baud and mode into hardware.
- `tiny_spi_txrx_bufs()` is the bitbang data mover for both interrupt and polling paths.
- `tiny_spi_irq()` services interrupt-mode byte progression and completes the active transfer.

## Control flow

Probe allocates a SPI host with private `tiny_spi` storage, sets basic controller properties, initializes the embedded bitbang controller, maps the MMIO resource, optionally requests an IRQ, obtains clock-frequency and baud-width from platform data or OF properties, and starts the bitbang engine with `spi_bitbang_start()`.

During setup, the driver computes the baud divider as `ceil(input_clock / (target_hz * 2)) - 1`, bounded by the configured baud-width. Transfer setup writes the baud register and control register. In IRQ mode, `tiny_spi_txrx_bufs()` seeds one or two bytes into the TX data register, arms the relevant status interrupt by writing the status register, and waits for `done`. The IRQ drains RX data, feeds more TX data if available, switches from TX-ready to TX-empty signaling near the end, and completes when the last byte is received. In polling mode, the transfer loop writes bytes directly, waits for TX-ready/TX-empty status bits, and optionally reads RX bytes.

Remove stops the bitbang engine and drops the controller reference.

## Dependencies

The driver depends on platform-device resources, MMIO accessors, optional OF properties, optional platform data from `linux/spi/spi_oc_tiny.h`, Linux completions, IRQ APIs, and the SPI bitbang core. It uses GPIO descriptors for chip select handling through the controller setting rather than implementing native chip-select handling in this file.

## Integration points

The SPI core sees this as a bitbang controller. The driver exposes `SPI_CPOL`, `SPI_CPHA`, and `SPI_CS_HIGH` mode bits, delegates transfer scheduling to `spi_bitbang`, and plugs in `.setup_transfer` plus `.txrx_bufs`. OF compatible `"opencores,tiny-spi-rtlsvn2"` and platform alias `"spi_oc_tiny"` bind devices to the driver.

## Risks

The polling wait helpers spin indefinitely until hardware reports status; there is no timeout in `tiny_spi_wait_txr()` or `tiny_spi_wait_txe()`. IRQ mode depends on the controller's status-write semantics and assumes transfer completion ordering matches the two-byte seed logic. The code only handles byte-sized transfers through `u8` buffers and does not advertise a custom bits-per-word mask. Missing or invalid clock-frequency/baud-width data can leave divider calculations dependent on zero/default state.

## Test/build signals

Build signals include `module_platform_driver(tiny_spi_driver)`, `MODULE_DEVICE_TABLE(of, tiny_spi_match)` under `CONFIG_OF`, and module alias metadata. Runtime signals include `dev_info()` logging mapped base and IRQ, request-IRQ failure handling, `spi_bitbang_start()` failure handling, and probe fallback between platform data and OF parsing.
