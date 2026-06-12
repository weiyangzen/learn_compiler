# Research: sources/linux/drivers/media/pci/ivtv/ivtv-queue.h

## Purpose
Defines inline DMA/PIO decision and cache-sync helpers plus prototypes for ivtv buffer queue and stream allocation functions.

## Important APIs/Data Structures
Constants include `IVTV_DMA_UNMAPPED` and `SLICED_VBI_PIO`. Inline helpers are `ivtv_might_use_pio`, `ivtv_use_pio`, `ivtv_might_use_dma`, `ivtv_use_dma`, `ivtv_buf_sync_for_cpu`, `ivtv_buf_sync_for_device`, `ivtv_stream_sync_for_cpu`, and `ivtv_stream_sync_for_device`.

## Control Flow
The inline flow decides whether a stream should use DMA or PIO, then conditionally performs DMA cache synchronization for stream buffers or SG descriptor memory. Non-inline queue operations are implemented in `ivtv-queue.c`.

## Dependencies
Depends on `struct ivtv_stream`, `struct ivtv_buffer`, DMA direction constants, `DMA_TO_DEVICE`, and PCI device state through `s->itv->pdev`.

## Integration Points
Used heavily by IRQ, stream, file I/O, and allocation paths to keep buffer movement and cache coherency consistent.

## Risks
Changing DMA/PIO predicates changes hardware transfer mode selection. Incorrect sync direction or size can cause stale data or memory corruption on non-coherent DMA architectures.

## Test/Build Signals
Build must verify inline users see complete stream/buffer definitions. Runtime signals include correct capture/decode data without byte corruption and no DMA API debug warnings.
