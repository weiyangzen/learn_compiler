# Research: sources/linux/drivers/iio/buffer/industrialio-buffer-dmaengine.c

## Purpose
This file adapts the generic IIO DMA buffer infrastructure to Linux DMAengine channels. It allocates hardware IIO buffers backed by DMAengine transfers and exposes setup/teardown helpers for converter drivers.

## Important APIs/data structures
`struct dmaengine_buffer` embeds an `iio_dma_buffer_queue`, stores the DMA channel, active block list, transfer alignment, and maximum segment size. Exported helpers are `iio_dmaengine_buffer_setup_ext()`, `iio_dmaengine_buffer_teardown()`, `devm_iio_dmaengine_buffer_setup_ext()`, and `devm_iio_dmaengine_buffer_setup_with_handle()`. The access ops reuse generic DMA buffer callbacks and implement dmabuf operations.

## Control flow
Allocation queries DMA slave capabilities, derives required alignment from source/destination address widths, initializes the generic queue, and attaches hardware buffer access ops. Submitting a block prepares either a DMA vector for an attached sg table or a slave single transfer for coherent file-I/O blocks, registers a completion callback, submits the descriptor, adds the block to the active list, and issues pending DMA. The completion callback removes the block, subtracts DMA residue from `bytes_used`, and hands the block back to the generic DMA queue.

## Dependencies
The file depends on DMAengine, scatterlists, DMA mapping limits, IIO buffer internals, and `IIO_DMA_BUFFER` exported symbols. It imports the `IIO_DMA_BUFFER` namespace.

## Integration points
Drivers with DMAengine-connected FIFOs call the setup helpers, usually with channel name `rx` or a caller-owned `struct dma_chan`. The helper attaches an `INDIO_BUFFER_HARDWARE` buffer and exposes `length_align_bytes`.

## Risks
Transfer size is rounded down to DMA alignment and capped by max segment size; invalid `bytes_used` returns `-EINVAL`. Abort must terminate DMA synchronously before handing active blocks back. Caller-owned channel setup uses a devm cleanup that frees the buffer but does not release the channel.

## Test/build signals
Build with `CONFIG_IIO_BUFFER_DMAENGINE` and DMAengine support. Runtime checks include channel request, slave caps handling, aligned length reporting, input and output transfer directions, sg-table dmabuf submission, residue accounting, and clean abort/teardown with no active-list leaks.
