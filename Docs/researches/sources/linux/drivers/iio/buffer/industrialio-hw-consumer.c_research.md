# Research: sources/linux/drivers/iio/buffer/industrialio-hw-consumer.c

## Purpose
This file implements the IIO hardware consumer helper for cases where an IIO provider is directly connected to another hardware block and data movement is handled by hardware buffers.

## Important APIs/data structures
`struct iio_hw_consumer` stores a list of provider buffers and all consumer channels. `struct hw_consumer_buffer` embeds an `iio_buffer`, provider `iio_dev`, and list node. Exported APIs are `iio_hw_consumer_alloc()`, `devm_iio_hw_consumer_alloc()`, `iio_hw_consumer_free()`, `iio_hw_consumer_enable()`, and `iio_hw_consumer_disable()`.

## Control flow
Allocation gets all IIO channels for a consumer device, groups them by provider IIO device, allocates one hardware-mode buffer per provider, and sets scan-mask bits for each requested channel. Enable iterates buffers and attaches them with `iio_update_buffers()`, rolling back already-enabled buffers on failure. Disable removes each buffer.

## Dependencies
The implementation depends on IIO consumer APIs, IIO buffer internals, bitmap allocation, list management, and devm cleanup actions.

## Integration points
Consumer drivers use this helper when hardware wiring rather than software reads defines the data path. The buffer access functions advertise `INDIO_BUFFER_HARDWARE` and only provide release handling.

## Risks
Failure paths must release both channels and buffer references. The release callback currently frees the `hw_consumer_buffer`; the scan mask is owned by the IIO buffer core path. Partial enable failures require reverse disable, which this file implements.

## Test/build signals
Build with `CONFIG_IIO_BUFFER_HW_CONSUMER`. Runtime checks include multi-provider grouping, correct scan masks, enable rollback on the first failed provider, devm cleanup, and clean disable ordering.
