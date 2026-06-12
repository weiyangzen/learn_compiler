# Research: sources/linux/drivers/media/pci/ivtv/ivtv-yuv.c

## Purpose
Implements YUV decoder playback support for ivtv, including user-DMA frame upload, ring-buffer frame selection, source/destination window setup, scaling/filter register programming, vsync-driven frame presentation, and cleanup.

## Important APIs/Data Structures
Exports `yuv_offset`, `ivtv_yuv_filter_check`, `ivtv_yuv_work_handler`, `ivtv_yuv_frame_complete`, `ivtv_yuv_setup_stream_frame`, `ivtv_yuv_udma_stream_frame`, `ivtv_yuv_prep_frame`, and `ivtv_yuv_close`. Core structures are `struct yuv_playback_info`, `struct yuv_frame_info`, `struct ivtv_dma_frame`, `struct ivtv_user_dma`, and YUV buffer offsets.

## Control Flow
Frame setup chooses a free hardware buffer, snapshots source/destination geometry, determines interlace/progressive treatment, and marks needed register updates. UDMA setup pins Y and UV user pages, creates SG descriptors, and waits for DMA completion. Vsync IRQs call frame completion and schedule `ivtv_yuv_work_handler`, which clamps/crops the display window and programs horizontal/vertical scaling registers and firmware filter coefficients. Close restores saved registers and frees blanking buffers.

## Dependencies
Depends on ivtv UDMA, register access, DMA mapping, atomic counters, wait queues, firmware filter tables, and decoder memory layout.

## Integration Points
Called from private ioctl YUV frame upload, decoder stream write path, IRQ decoder data requests, vsync handling, and framebuffer OSD tracking.

## Risks
Register programming is hardware-specific and sensitive to geometry rounding. Bad page mapping or SG splitting can corrupt decoder memory. OSD tracking couples framebuffer pan/size changes to YUV output.

## Test/Build Signals
Runtime signals include successful YUV frame DMA, smooth ring-buffer advance on vsync, correct crop/scale at edge coordinates, no DMA timeouts, and MPEG playback recovery after `ivtv_yuv_close`.
