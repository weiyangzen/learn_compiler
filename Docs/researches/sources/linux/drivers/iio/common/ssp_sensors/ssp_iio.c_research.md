# Research: sources/linux/drivers/iio/common/ssp_sensors/ssp_iio.c

## Purpose
Provides common IIO buffer helpers for SSP child sensor drivers. It allocates per-sensor scan buffers, enables or disables SSP sensor acquisition around buffer use, and pushes timestamped samples received from the sensorhub into IIO buffers.

## Important APIs/Data Structures
- `ssp_common_buffer_postenable()` allocates `ssp_sensor_data.buffer` and enables the corresponding SSP sensor.
- `ssp_common_buffer_postdisable()` disables the sensor and frees the buffer.
- `ssp_common_process_data()` copies a received frame into the allocated scan buffer and pushes it with an adjusted timestamp.
- `struct ssp_sensor_data` private data supplies the sensor type, buffer pointer, and process callback wiring.

## Control Flow
When an IIO buffer is enabled, the helper allocates a DMA-capable buffer sized by `indio_dev->scan_bytes`, then asks the parent SSP driver to enable the sensor with its current delay. When the buffer is disabled, it disables the sensor first and frees the scan buffer only on successful disable. Data processing copies the incoming sample bytes, adds a little-endian 32-bit time delta from the end of the frame to the base timestamp, and calls `iio_push_to_buffers_with_timestamp()`.

## Dependencies
Depends on IIO core, IIO buffer/kfifo support, SSP exported helpers from the parent driver, unaligned little-endian access, and unit constants for timestamp scaling. The parent `ssp_data` is found by walking from the child IIO device to the grandparent device driver data.

## Integration Points
SSP accelerometer, gyroscope, and similar child drivers can use these callbacks in their buffer setup and frame-processing paths. The file exports its helpers in the `IIO_SSP_SENSORS` namespace and imports that same namespace for parent SSP APIs.

## Risks
The buffer is allocated in postenable because scan size is known then, so any caller that processes data before successful postenable risks a null buffer. `ssp_common_process_data()` assumes the incoming frame contains `len` sample bytes followed by a little-endian 32-bit offset; malformed lengths can produce bad timestamps. Postdisable returns early on disable failure and does not free the buffer in that path.

## Test/Build Signals
Build signals include module import/export namespace checks and successful linkage with SSP child drivers. Runtime signals include buffer enable/disable success, sensor enable refcount behavior in the parent, and valid IIO buffer samples with expected timestamps.
