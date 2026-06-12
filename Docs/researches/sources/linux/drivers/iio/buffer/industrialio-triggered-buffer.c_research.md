# Research: sources/linux/drivers/iio/buffer/industrialio-triggered-buffer.c

## Purpose
This file provides helper functions to set up an IIO triggered buffer by allocating a kfifo buffer, allocating a pollfunc, attaching the buffer to the IIO device, and registering devm cleanup variants.

## Important APIs/data structures
The exported APIs are `iio_triggered_buffer_setup_ext()`, `iio_triggered_buffer_cleanup()`, and `devm_iio_triggered_buffer_setup_ext()`. They allocate `struct iio_buffer` via `iio_kfifo_allocate()` and `struct iio_poll_func` via `iio_alloc_pollfunc()`.

## Control flow
Setup rejects devices that already have `indio_dev->buffer`, allocates the kfifo buffer, allocates the pollfunc with top and threaded handlers, stores setup ops, marks `INDIO_BUFFER_TRIGGERED`, sets buffer direction and optional attributes, and attaches the buffer. Cleanup deallocates the pollfunc and drops the kfifo buffer. The devm helper registers cleanup with `devm_add_action_or_reset()`.

## Dependencies
The helper depends on IIO kfifo buffers, IIO trigger consumer pollfuncs, IIO buffer attachment, and module exports. Kconfig selects both `IIO_TRIGGER` and `IIO_KFIFO_BUF`.

## Integration points
Many IIO drivers call this just before device registration to add standard triggered-buffer support without hand-writing allocation and cleanup boilerplate.

## Risks
Cleanup assumes this helper owns `indio_dev->buffer`, so setup returns `-EADDRINUSE` if another buffer is already attached. Error unwinding must deallocate pollfunc and kfifo in the right order. Callers must invoke setup only after the IIO device metadata is otherwise initialized.

## Test/build signals
Build with `CONFIG_IIO_TRIGGERED_BUFFER`. Runtime checks include successful buffer attach, pollfunc naming, handler invocation through triggers, cleanup after failed attach, devm cleanup on probe failure, and rejection when a buffer is already present.
