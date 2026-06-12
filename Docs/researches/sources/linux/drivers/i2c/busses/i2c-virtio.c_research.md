# Research: sources/linux/drivers/i2c/busses/i2c-virtio.c

## Purpose
This file implements the Virtio I2C adapter driver. It maps Linux I2C messages to virtqueue requests conforming to the Virtio I2C specification and registers a virtual I2C adapter.

## Important APIs and Data Structures
`struct virtio_i2c` holds the virtio device, adapter, and single message virtqueue. `struct virtio_i2c_req` holds completion, output header, optional DMA-safe message buffer, and input status header. The driver requires feature `VIRTIO_I2C_F_ZERO_LENGTH_REQUEST`. `virtio_algorithm` provides `.xfer` and functionality.

## Control Flow
Probe validates the mandatory zero-length feature, allocates state, creates the single virtqueue, initializes adapter metadata, attaches the parent ACPI companion, and registers the adapter. `virtio_i2c_xfer()` allocates one request per message, queues scatterlists with `virtio_i2c_prepare_reqs()`, kicks the virtqueue, and waits for completions in `virtio_i2c_complete_reqs()`. The virtqueue callback completes requests returned by `virtqueue_get_buf()`.

## Dependencies
The driver depends on virtio core APIs, virtio I2C protocol definitions, scatterlists, completions, DMA-safe I2C message buffers, ACPI companion propagation, and the I2C core.

## Integration Points
It binds to `VIRTIO_ID_I2C_ADAPTER` via `module_virtio_driver()`. Freeze and restore delete and recreate virtqueues for sleep/resume. `ACPI_COMPANION_SET()` allows devices described under the parent to probe on the virtual adapter.

## Risks
Only 7-bit addressing is supported. Partial queueing still kicks the device to avoid leaving the virtqueue undefined; callers then receive a count of completed messages. Interruptible waits convert interruptions into a failed transfer sequence but still releases all DMA-safe buffers.

## Test and Build Signals
Build requires virtio, virtio IDs/config, I2C, and ACPI headers. Runtime validation should include zero-length requests, multi-message transfer failure propagation, read buffer copyback, queue setup failure, freeze/restore, and status values other than `VIRTIO_I2C_MSG_OK`.
