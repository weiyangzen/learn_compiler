# Research: sources/linux/include/linux/iio/buffer-dmaengine.h

## Purpose
This header exposes DMAengine-backed IIO buffer setup and teardown helpers.

## Important APIs/Data Structures
APIs include `iio_dmaengine_buffer_setup_ext()`, `iio_dmaengine_buffer_teardown()`, managed setup helpers, and convenience macros for default flags. Managed variants can return a buffer handle or attach setup to device-managed cleanup.

## Control Flow
Drivers request a DMAengine buffer for an IIO device and channel name, optionally receive the created `iio_buffer`, and rely on explicit teardown or devm cleanup to release it.

## Dependencies
It includes `linux/iio/buffer.h` and forward-declares `struct iio_dev`, `struct device`, and `struct dma_chan`.

## Integration Points
IIO drivers that use DMAengine for buffered capture or output include this header during probe to wire DMA channels into the IIO buffer core.

## Risks
The DMA channel name must match platform resources. Teardown must balance non-managed setup. Incorrect buffer flags can expose unsupported access modes.

## Test/Build Signals
Build DMAengine-backed IIO drivers. Runtime signals include probe-time DMA channel acquisition, buffered capture/output, managed cleanup on probe failure, and module removal.
