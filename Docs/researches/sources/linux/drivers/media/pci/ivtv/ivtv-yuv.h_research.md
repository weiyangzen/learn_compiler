# Research: sources/linux/drivers/media/pci/ivtv/ivtv-yuv.h

## Purpose
Defines YUV decoder constants and declares the YUV playback API used by ioctl, stream, IRQ, and framebuffer paths.

## Important APIs/Data Structures
Defines UV plane offset, firmware filter table offsets, and update flags for horizontal, vertical, and invalid updates. Exports `yuv_offset` and YUV helper prototypes for filter checking, stream frame setup, UDMA stream frames, completion, private DMA frame preparation, close, and deferred work.

## Control Flow
No executable flow beyond constants. The update flags guide `ivtv_yuv_work_handler` in deciding which register groups to reprogram.

## Dependencies
Requires `IVTV_YUV_BUFFERS`, `struct ivtv`, `struct ivtv_dma_frame`, user pointer annotations, and `u32` from driver headers.

## Integration Points
Included by IRQ code, streams, ioctl handling, and YUV implementation. `yuv_offset` is also used when vsync selects the next display buffer.

## Risks
Changing offsets or flags breaks alignment with firmware memory layout and register update semantics.

## Test/Build Signals
Build catches missing symbols. Runtime validation should include `ivtv_yuv_filter_check` passing and visible YUV output with correct UV alignment.
