# Research: sources/linux/drivers/iio/buffer/industrialio-buffer-cb.c

## Purpose
This file implements an IIO callback buffer for in-kernel consumers that want pushed samples delivered to a callback instead of read through userspace file I/O.

## Important APIs/data structures
`struct iio_cb_buffer` embeds `struct iio_buffer` and stores the callback, private data, acquired consumer channels, and provider IIO device. Exported APIs include `iio_channel_get_all_cb()`, `iio_channel_cb_set_buffer_watermark()`, `iio_channel_start_all_cb()`, `iio_channel_stop_all_cb()`, `iio_channel_release_all_cb()`, `iio_channel_cb_get_channels()`, and `iio_channel_cb_get_iio_dev()`.

## Control flow
Allocation validates the callback, allocates a buffer, acquires all channels for a consumer device, verifies all channels belong to one IIO device, and builds a scan mask from channel scan indexes. Starting calls `iio_update_buffers()` to attach the callback buffer; stopping removes it. The buffer `store_to` callback invokes the consumer callback directly.

## Dependencies
The implementation depends on IIO consumer APIs, `iio_buffer` internals, bitmap allocation, and kernel memory management. The callback must be safe in any context and must not sleep.

## Integration points
In-kernel clients use this helper for push-style consumption of samples from an IIO provider. The buffer advertises software and triggered modes through `iio_cb_access`.

## Risks
All selected channels must come from the same provider device; mixed-device channel lists fail with `-EINVAL`. Callback context constraints are caller-visible. Releasing must happen through `iio_channel_release_all_cb()` so channels and buffer references are both dropped.

## Test/build signals
Build requires `CONFIG_IIO_BUFFER_CB`. Runtime validation includes successful channel acquisition, scan-mask construction, watermark rejection for zero, callback invocation on pushed data, and clean start/stop/release behavior.
