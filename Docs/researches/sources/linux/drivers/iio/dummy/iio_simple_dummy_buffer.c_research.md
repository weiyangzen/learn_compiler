# Research: sources/linux/drivers/iio/dummy/iio_simple_dummy_buffer.c

## Purpose
This file implements optional triggered-buffer support for the IIO simple dummy driver. It demonstrates how a driver can push active scan channels plus timestamps into an IIO buffer.

## Important APIs and Data Structures
`fakedata[]` provides fixed sample values indexed by `enum iio_simple_dummy_scan_elements`. `struct dummy_scan` contains one `s16` value per fake data element plus an aligned timestamp. `iio_simple_dummy_trigger_h()` is the threaded trigger handler. `iio_simple_dummy_configure_buffer()` and `iio_simple_dummy_unconfigure_buffer()` are called by the main driver.

## Control Flow
Buffer configuration calls `iio_triggered_buffer_setup()` with the trigger handler. On each trigger, the handler allocates a scan buffer, copies values for active channels in scan order, pushes them with `iio_push_to_buffers_with_ts()`, frees the temporary scan allocation, and notifies trigger completion. Cleanup calls `iio_triggered_buffer_cleanup()`.

## Dependencies
The file depends on IIO buffer, trigger consumer, and triggered-buffer helpers, plus the shared dummy header for scan indexes.

## Integration Points
It is linked into `iio_dummy.o` only when `CONFIG_IIO_SIMPLE_DUMMY_BUFFER` is enabled. The main driver always calls configure/unconfigure through real functions or header stubs. The fake scan data relies on channel scan indexes from `iio_simple_dummy.c`.

## Risks
The handler dynamically allocates on every trigger, which is simple for a reference driver but not ideal for high-rate hardware. The pushed `sizeof(*scan)` includes all fake data slots even if fewer active channels are copied; this mirrors example code but is a layout detail to preserve deliberately.

## Test/Build Signals
Build requires `IIO_BUFFER`, `IIO_TRIGGER`, `IIO_KFIFO_BUF`, and `IIO_TRIGGERED_BUFFER`. Runtime checks include enabling buffer scan elements, using a sysfs trigger, reading samples with timestamps, and ensuring trigger completion is always notified.
