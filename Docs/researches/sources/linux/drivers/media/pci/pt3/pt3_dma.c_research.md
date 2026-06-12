# Research: sources/linux/drivers/media/pci/pt3/pt3_dma.c

## Purpose
This file implements PT3 DMA buffer allocation, descriptor ring construction, hardware DMA start/stop, buffer canary initialization, and polling-time demux processing.

## Important APIs/Data Structures
- `pt3_alloc_dmabuf()` allocates coherent data buffers and descriptor pages and links descriptors circularly.
- `pt3_free_dmabuf()` releases data and descriptor buffers.
- `pt3_init_dmabuf()` marks access units with canaries before streaming.
- `pt3_start_dma()` and `pt3_stop_dma()` program per-frontend DMA registers.
- `pt3_proc_dma()` detects newly written access units and feeds TS packets to the DVB demux.

## Control Flow
Allocation creates `num_bufs` coherent data buffers, initializes canaries, allocates descriptor pages, and fills each descriptor with one page-sized data transfer and a pointer to the next descriptor, wrapping back to the first. Start resets DMA, writes the first descriptor address, and sets run. Stop requests stop and polls status up to five times. Processing checks canaries at the current access unit; when hardware overwrites them, it advances, demuxes complete TS packet ranges, restores the previous canary, and updates ring indices.

## Dependencies
The file depends on the shared PT3 structures/register constants in `pt3.h`, coherent DMA APIs, MMIO accessors, and DVB demux software filtering.

## Integration Points
`pt3.c` calls allocation during adapter setup, initializes and polls DMA from the fetch thread, and starts/stops DMA from demux feed callbacks and PM paths.

## Risks
Canary-based detection assumes the hardware never leaves `0x74` as the first byte of an unwritten access unit after valid DMA. Descriptor construction must avoid crossing buffer and descriptor page boundaries. `pt3_stop_dma()` waits only about 250 ms total before returning `-EIO`, so slow hardware stop can be reported as failure.

## Test/Build Signals
Runtime success is reflected by demux packet flow after `pt3_start_dma()`. Failure signals include DMA buffer allocation errors from `pt3.c`, stop-streaming warnings, and lack of TS packets despite active feeds.
