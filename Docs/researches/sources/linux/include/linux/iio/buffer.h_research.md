# Research: sources/linux/include/linux/iio/buffer.h

## Purpose
This header defines the public generic IIO buffer interface used by IIO drivers to push or pop scan data.

## Important APIs/Data Structures
`enum iio_buffer_direction` distinguishes input and output buffers. APIs include `iio_push_to_buffers()`, `iio_pop_from_buffer()`, timestamped push helpers, unaligned timestamp push, scan-mask validation, and buffer attachment.

## Control Flow
Drivers collect sample data, optionally append a timestamp if the device scan includes one, validate the provided storage length, and push data into active buffers. Output users pop data from buffers. Buffer attachment connects a driver-provided buffer to an IIO device.

## Dependencies
It includes sysfs and `linux/iio/iio.h` for device and scan metadata.

## Integration Points
Triggered buffers, direct driver sampling paths, IIO output devices, and custom buffer implementations use this common API.

## Risks
`iio_push_to_buffers_with_timestamp()` is deprecated in favor of the length-checked helper. Pushing undersized storage risks memory overwrite, which the newer helper guards against. Timestamp offset depends on `indio_dev->scan_bytes`.

## Test/Build Signals
Build IIO drivers using buffers. Runtime signals include timestamped capture, undersized-buffer rejection, one-hot scan mask validation, buffer attachment, and output pop behavior.
