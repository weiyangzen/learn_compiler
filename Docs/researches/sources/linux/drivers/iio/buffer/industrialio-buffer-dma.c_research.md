# Research: sources/linux/drivers/iio/buffer/industrialio-buffer-dma.c

## Purpose
This file provides the generic IIO DMA buffer queue infrastructure. It manages block allocation, ownership state transitions, file I/O double buffering, dmabuf attachment/enqueue, DMA fence signalling, and common IIO buffer callbacks for DMA-capable drivers.

## Important APIs/data structures
Core objects are `struct iio_dma_buffer_queue` and `struct iio_dma_buffer_block` from the public DMA buffer header. Exported APIs include `iio_dma_buffer_init()`, `iio_dma_buffer_exit()`, `iio_dma_buffer_release()`, `iio_dma_buffer_request_update()`, `iio_dma_buffer_enable()`, `iio_dma_buffer_disable()`, `iio_dma_buffer_read()`, `iio_dma_buffer_write()`, `iio_dma_buffer_usage()`, `iio_dma_buffer_block_done()`, `iio_dma_buffer_block_list_abort()`, dmabuf attach/detach/enqueue helpers, queue lock helpers, and length/bytes-per-datum setters.

## Control flow
`request_update` sizes two file-I/O blocks, reuses or reallocates coherent DMA memory, and queues input blocks. `enable` marks the queue active and submits queued blocks through the driver's `ops->submit()`. Completion paths call `iio_dma_buffer_block_done()`, set the block done, signal dmabuf fences, drop references, and wake pollers. File reads/writes dequeue a completed block, copy whole datums to or from userspace, and requeue or resubmit the block. Disable calls the optional driver abort callback.

## Dependencies
The code depends on IIO buffer internals, DMA coherent allocation, dma-buf and dma-fence APIs, mutexes, spinlocks, workqueues for atomic release, copy-to/from-user, and poll wakeups.

## Integration points
Hardware-specific DMA buffer drivers embed or wrap `iio_dma_buffer_queue`, provide `struct iio_dma_buffer_ops`, and reuse these callbacks in their `iio_buffer_access_funcs`. `industrialio-buffer-dmaengine.c` is the primary in-tree integration in this file set.

## Risks
Block lifetime is reference-counted and stateful; missing `iio_dma_buffer_block_done()` from a driver can strand blocks. File I/O mode is disabled when dmabufs are attached, so callers must handle `-EBUSY`. Queue locking is required around dmabuf enqueue. Bytes used must be a multiple of datum size to avoid partial samples.

## Test/build signals
Build requires `CONFIG_IIO_BUFFER_DMA` and namespace imports by users. Runtime signals include no block leaks across enable/disable, correct poll readiness for input/output directions, fence signalling on success/abort/error, file I/O reads and writes at datum granularity, and dmabuf attach/enqueue rejection in invalid states.
