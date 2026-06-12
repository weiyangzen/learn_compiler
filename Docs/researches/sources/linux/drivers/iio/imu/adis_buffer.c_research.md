# Research: sources/linux/drivers/iio/imu/adis_buffer.c

## Purpose

This file is common ADIS16xxx IIO buffer support. It builds SPI transfer messages for selected scan channels or burst mode, supplies the default triggered-buffer handler, handles page restoration before reads on paged devices, and provides a managed helper for setting up IIO buffers and triggers for ADIS drivers.

## Important APIs/Data Structures

- `adis_update_scan_mode()` is exported in namespace `IIO_ADISLIB` and prepares `adis->xfer`, `adis->buffer`, and `adis->msg` for the active IIO scan mask.
- `adis_update_scan_mode_burst()` handles devices with `adis->data->burst_len`, allocating a burst receive buffer and a trailing two-byte transmit command.
- `adis_trigger_handler()` is the default trigger handler used when a device driver does not supply a custom burst/data parser.
- `adis_paging_trigger_handler()` restores `PAGE_ID` to 0 under `adis->state_lock` before performing the SPI message on paged devices.
- `devm_adis_setup_buffer_and_trigger_with_attrs()` wraps `devm_iio_triggered_buffer_setup_ext()`, optional ADIS trigger probing, and managed cleanup.

## Control Flow

- When IIO changes the active scan mask, `adis_update_scan_mode()` frees the previous transfer/buffer storage and either prepares a burst transaction or builds one 16-bit SPI transfer per scan word plus a final receive transfer.
- Non-burst mode emits register read commands in scan order, adding the high register first for 32-bit channels and configuring receive buffers one transfer behind the transmitted read command.
- Burst mode creates two transfers: a two-byte burst request and a receive transfer sized to the fixed burst length plus any device-added extra burst bytes.
- The default trigger handler runs the prepared SPI message, pushes `adis->buffer` with the poll timestamp, and notifies the trigger core that the interrupt is done.
- Managed setup installs the triggered buffer with optional custom handler/setup ops/attributes, probes an ADIS data-ready trigger if the SPI device has an IRQ, and registers a cleanup action for allocated buffer state.

## Dependencies

- Depends on SPI, IIO core, IIO buffer and triggered buffer helpers, IIO trigger consumer APIs, mutex support, and the common ADIS data structures from `<linux/iio/imu/adis.h>`.
- Calls `devm_adis_probe_trigger()` from the companion trigger helper when an IRQ is available.

## Integration Points

- ADIS sensor drivers call this file through `adis_update_scan_mode()` in their `iio_info` and through `devm_adis_setup_buffer_and_trigger*()` during probe.
- Device-specific drivers may override the trigger handler when burst payload validation, FIFO behavior, or custom channel packing is required.
- The buffer setup helper accepts extra buffer attributes, allowing FIFO-capable drivers to expose hardware FIFO controls while using common trigger plumbing.

## Risks

- The transfer construction assumes ADIS read latency semantics where receive data is shifted by one transfer; changing scan order or 32-bit channel handling can corrupt buffered data.
- Burst buffers reserve trailing transmit bytes after the maximum receive length, so `burst_len`, `burst_max_len`, and `burst_extra_len` must remain consistent.
- Paged devices must not read burst data from the wrong page; the paging path is locked but only used when `has_paging` is set correctly.
- Cleanup frees only `adis->buffer` and `adis->xfer`; callers must not keep separate ownership of those allocations.

## Test/Build Signals

- Build signal: exports `adis_update_scan_mode` and depends on `devm_adis_probe_trigger` resolving from the ADIS trigger helper.
- Runtime signal: enabling an IIO buffer should allocate transfers, read selected channels in the expected order, and push timestamped samples.
- Paged-device signal: buffered reads should continue to work after other code accesses nonzero ADIS pages.
