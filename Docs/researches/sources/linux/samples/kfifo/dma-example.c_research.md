# Research: sources/linux/samples/kfifo/dma-example.c

## Purpose

kfifo DMA sample demonstrating scatterlist preparation and completion for DMA-like input and output operations.

## Important APIs and Data Structures

Uses dynamic `struct kfifo`, `kfifo_alloc/free`, `kfifo_in`, `kfifo_put`, `kfifo_skip`, `kfifo_dma_in_prepare()`, `kfifo_dma_in_finish()`, `kfifo_dma_out_prepare()`, `kfifo_dma_out_finish()`, and scatterlist helpers.

## Control Flow

Init allocates a 32-byte FIFO, seeds data, skips one byte to create wraparound space, prepares an SG list for DMA input, simulates receiving zero bytes, prepares an SG list for transmitting eight bytes, simulates transmitting five bytes, and checks the final FIFO length is seven. Exit frees the FIFO.

## Dependencies

Depends on kfifo DMA helpers, scatterlist API, DMA-mapping headers, and module logging.

## Integration Points

Built with `CONFIG_SAMPLE_KFIFO`; provides a template for drivers that need to map FIFO free/used regions into DMA scatterlists.

## Risks

The sample does not perform real DMA mapping or cache synchronization; early error paths after allocation can leak the FIFO because init returns before exit is registered; fixed expected length assumes unchanged setup.

## Test and Build Signals

Build with kfifo samples. Runtime signal is SG entry logging and `test passed`; failure signals are zero SG entries or final size mismatch.
