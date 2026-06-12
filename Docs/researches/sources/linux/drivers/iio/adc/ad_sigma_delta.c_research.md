# Research: sources/linux/drivers/iio/adc/ad_sigma_delta.c

## Purpose

This file provides shared support code for Analog Devices sigma-delta ADC drivers. It abstracts SPI register access, reset, calibration, single conversions, data-ready IRQ handling, triggered buffers, scan-mask validation, optional SPI offload plus DMA streaming, and common initialization for device-specific sigma-delta frontends.

## Important APIs and Data Structures

- The central object is `struct ad_sigma_delta`, defined by the public header and initialized here by `ad_sd_init()`.
- `ad_sd_set_comm()`, `ad_sd_write_reg()`, `ad_sd_read_reg()`, and `ad_sd_reset()` are exported register/control helpers.
- `ad_sd_calibrate()` and `ad_sd_calibrate_all()` run per-channel calibration sequences.
- `ad_sigma_delta_single_conversion()` performs one direct conversion with direct-mode claiming and data-ready completion.
- Buffer setup is handled by `devm_ad_sd_setup_buffer_and_trigger()`, `ad_sd_buffer_postenable()`, `ad_sd_buffer_predisable()`, and `ad_sd_trigger_handler()`.
- `ad_sd_data_rdy_trig_poll()` is the data-ready IRQ handler that completes waits and polls the IIO trigger.

## Control Flow

Device-specific drivers call `ad_sd_init()` with SPI and `ad_sigma_delta_info`, then call `devm_ad_sd_setup_buffer_and_trigger()` if buffered operation is needed. Direct conversion selects the channel, locks the SPI bus, keeps chip select asserted, clears pending events, sets single-conversion mode, enables the data-ready IRQ, waits for completion, reads the data register, disables IRQ, returns to idle, disables the channel, unlocks, and extracts the sample. Buffered operation configures active slots, allocates or resizes the aggregate sample buffer, builds and optimizes a data-read SPI message, locks the SPI bus, clears stale events, enters continuous mode, then either enables SPI offload data-ready triggering or enables the IRQ. The trigger handler reads one sample, validates status-appended channel sequencing for multi-slot scans, assembles full scan frames, pushes timestamps, and re-enables IRQ handling.

## Dependencies

The helper depends on SPI core and locked SPI transfers, completions, GPIO descriptors for optional RDY line sampling, IRQ APIs, spinlocks, IIO core, IIO triggers, IIO triggered buffers, DMAengine IIO buffers, and SPI offload consumer APIs. It exports symbols under the `IIO_AD_SIGMA_DELTA` namespace and imports `IIO_DMAENGINE_BUFFER`.

## Integration Points

Device-specific drivers supply callbacks and flags through `ad_sigma_delta_info`, including register layout, read mask, reset clocks, mode/channel control, optional status channel mask, IRQ flags, slot count, and SPI offload support. Firmware can provide named `rdy` IRQs or an `rdy` GPIO; otherwise `spi->irq` is used. The helper registers a private IIO trigger for non-offload paths and sets up DMAengine buffers for offload-capable devices.

## Risks

The file manages subtle ordering among SPI bus locking, chip-select retention, IRQ enable/disable, pending-event clearing, and mode transitions. RDY sharing with MISO requires careful filtering through `rdy_gpiod`; reading status at the wrong time can retrigger IRQs on affected devices. Multi-slot buffered scans require device drivers to provide `update_scan_mode()` and `disable_all()`. Status-appended sequencing can drop samples on desync, so status mask correctness matters. Offload and non-offload paths share setup semantics but differ in trigger and buffer ownership.

## Test and Build Signals

Build should include this helper with sigma-delta ADC users, SPI offload optional paths, and DMAengine buffer support. Runtime testing should cover reset, register read/write sizes, single conversions, calibration timeout and success, continuous buffered scans with one and multiple slots, RDY GPIO versus IRQ-only behavior, suspend-like cleanup through buffer disable, and SPI offload streaming. Important failure signals include conversion timeout `-EIO`, invalid slot/callback configuration in `ad_sd_init()`, pending-event clear errors, IRQ filtering returning `IRQ_NONE`, and DMA/offload setup failures.
