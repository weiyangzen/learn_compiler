# Research: sources/linux/drivers/comedi/drivers/mite.c

## Purpose
This file is a shared Comedi helper for National Instruments boards using the MITE PCI interface chip. It is not a leaf device driver; instead it supplies DMA-channel management, DMA ring management, synchronization helpers, and bridge initialization for other drivers.

## Important APIs/data structures
- `mite_attach()` / `mite_detach()` allocate, map, initialize, and free a `struct mite`.
- `mite_alloc_ring()`, `mite_free_ring()`, `mite_buf_change()`, and `mite_init_ring_descriptors()` manage coherent DMA descriptor rings tied to Comedi async buffers.
- `mite_request_channel[_in_range]()` and `mite_release_channel()` allocate DMA channels to client drivers.
- `mite_prep_dma()`, `mite_dma_arm()`, and `mite_dma_disarm()` program and control transfers.
- `mite_sync_dma()`, `mite_ack_linkc()`, `mite_done()`, and `mite_bytes_in_transit()` help client interrupt handlers reconcile hardware progress with Comedi buffers.

## Control flow
Client drivers call `mite_attach()` during their attach path. That allocates the `struct mite`, initializes per-channel bookkeeping, and delegates to `mite_setup()`, which remaps the MITE MMIO bar, remaps the DAQ device window, configures the chosen device window, enables undocumented burst bits, discovers channel count/FIFO size from `MITE_CSIGR`, and resets/disables all DMA channels.

For streaming operation, a client typically allocates a ring, lets `mite_buf_change()` build descriptor memory for the current Comedi async buffer, requests a DMA channel, calls `mite_prep_dma()` with device and memory widths, and then arms the channel. During interrupts or polling, the client uses `mite_ack_linkc()` or `mite_sync_dma()` to move bytes between hardware accounting and Comedi buffer accounting. On shutdown, `mite_release_channel()` disables the DMA engine state and the client frees the ring and detaches the MITE object.

## Dependencies
- Linux PCI/MMIO, DMA-coherent allocation, spinlocks, slab allocation, and log2 helpers.
- Comedi PCI and async-buffer APIs.
- Public type declarations from `mite.h`.

## Integration points
- Exported GPL symbols are intended for reuse by multiple other Comedi drivers.
- Integrates with Comedi async buffers by reading/writing `buf_*_count`, alloc/free counts, and scan progress.
- Programs MITE-specific device windows and DMA registers that sit between the host PCI interface and a board-specific DAQ ASIC.

## Risks
- Several behaviors depend on hardware-specific undocumented knowledge, notably the “unknown DMA burst” register enable bits.
- Buffer overwrite/underrun detection uses lower/upper bound accounting rather than exact byte counts, so edge cases are possible.
- Link-complete interrupts can be frequent; the comments acknowledge the interrupt load tradeoff.
- `MAX_MITE_DMA_CHANNELS` caps visible channels even if the chip reports more.

## Test/build signals
- The file exports many helper symbols, which is a strong signal that it is infrastructure used elsewhere rather than standalone functionality.
- Debug and warning paths are present for ring sizing, DMA underrun/overwrite, and invalid transfer widths.
- There are no self-tests in the file; real verification depends on downstream board drivers exercising the helper on hardware.
