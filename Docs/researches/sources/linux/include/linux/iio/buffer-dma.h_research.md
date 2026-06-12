# Research: sources/linux/include/linux/iio/buffer-dma.h

## Purpose
This header defines the generic DMA-backed IIO buffer queue implementation contract.

## Important APIs/Data Structures
`enum iio_block_state` models block lifecycle. `struct iio_dma_buffer_block` tracks DMA block state, size, bytes used, queue linkage, file I/O flags, kref, DMA-buf attachment/fence/scatterlist state, and cyclic operation. `struct iio_dma_buffer_queue_fileio` tracks file I/O blocks and position. `struct iio_dma_buffer_queue` embeds `struct iio_buffer`, device pointer, ops, locks, incoming list, activity flag, DMABUF count, and file I/O state. `struct iio_dma_buffer_ops` supplies `submit()` and `abort()` callbacks.

## Control Flow
The core initializes a queue, configures length and bytes per datum, enables it, submits blocks through driver callbacks, marks blocks done, services read/write, and aborts or releases blocks on shutdown. DMABUF helpers attach, enqueue, detach, and signal completion through fences.

## Dependencies
It includes atomic, list, kref, spinlock, mutex, and `linux/iio/buffer_impl.h`.

## Integration Points
DMA-capable IIO buffer implementations and DMAengine wrappers use this layer to connect IIO buffer semantics to driver-specific DMA submission.

## Risks
Block state transitions, kref lifetime, and queue locking are concurrency-sensitive. DMABUF fence signaling must happen exactly once. Buffer sizes and cyclic handling must match DMA controller capabilities.

## Test/Build Signals
Build DMA IIO buffer users. Runtime signals include enable/disable, read/write file I/O, block completion, abort paths, length/BPD updates, DMABUF attach/enqueue/detach, and race tests around shutdown.
