# Research: sources/linux/drivers/iio/buffer/kfifo_buf.c

## Purpose
This file implements the software kfifo-backed IIO buffer used by triggered and software-buffered drivers. It provides datum-sized FIFO storage, userspace read/write callbacks, and a devm attach helper.

## Important APIs/data structures
`struct iio_kfifo` embeds `struct iio_buffer`, `struct kfifo`, a user mutex, and an `update_needed` flag. Exported APIs are `iio_kfifo_allocate()`, `iio_kfifo_free()`, and `devm_iio_kfifo_buffer_setup_ext()`. `kfifo_access_funcs` supplies store, read, write, availability, update, length, bytes-per-datum, remove, and release callbacks.

## Control flow
Allocation initializes the IIO buffer with default length 2 and marks the FIFO for update. `request_update` allocates or resets the kfifo based on current datum size and length. Producers store one datum with `kfifo_in`; userspace reads and writes through `kfifo_to_user` and `kfifo_from_user`. Changing length or bytes-per-datum marks the FIFO for reallocation on the next update.

## Dependencies
The implementation depends on Linux kfifo, IIO buffer internals, mutexes, user-copy helpers, poll wakeups, and devm actions.

## Integration points
Triggered-buffer setup uses `iio_kfifo_allocate()` directly. Drivers can also call `devm_iio_kfifo_buffer_setup_ext()` to attach a software buffer with optional setup ops and buffer attributes.

## Risks
The allocation guard prevents overflow after kfifo rounds length to a power of two. Reads/writes smaller than one element return `-EINVAL`. `store_to` returns `-EBUSY` when full, so producers need backpressure handling. Changing datum size or length requires a request-update cycle before the new FIFO exists.

## Test/build signals
Build with `CONFIG_IIO_KFIFO_BUF`. Runtime tests should cover buffer length minimum of 2, bytes-per-datum changes, FIFO reset/reallocation, producer overflow behavior, userspace read/write element sizing, `data_available`, `space_available`, and poll wakeups after remove.
