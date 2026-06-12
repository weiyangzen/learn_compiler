# Research: sources/linux/drivers/media/platform/renesas/rzg2l-cru/rzg2l-video.c

## Purpose

`rzg2l-video.c` implements the CRU capture video node, vb2 DMA queue, hardware buffer-slot management, image-converter programming, and interrupt handling for RZ/G2L and related CRU variants.

## Important APIs/Data Structures

- `struct rzg2l_cru_buffer` wraps a `vb2_v4l2_buffer` with a queue list node.
- Register access helpers route logical register IDs through `cru->info->regs`.
- `rzg2l_cru_qops`, `rzg2l_cru_ioctl_ops`, `rzg2l_cru_fops`, and `rzg2l_cru_video_media_ops` expose vb2, V4L2 ioctl, file, and media-link operations.
- Cross-file functions include `rzg2l_cru_dma_register()`, `rzg2l_cru_video_register()`, `rzg2l_cru_start_image_processing()`, `rzg2l_cru_stop_image_processing()`, and IRQ/interrupt helpers.

## Control Flow

DMA registration initializes locks, the V4L2 device, vb2 queue, buffer list, and spinlock. Video registration initializes a default UYVY capture format, registers the video device, and registers the media device. Buffer queueing adds userspace buffers to `cru->buf_list`; hardware slots are filled from that list or from a scratch buffer to keep capture running when userspace is late.

STREAMON resumes runtime PM, enables the video clock, deasserts resets, allocates scratch DMA memory, starts the upstream media pipeline, and enters `RZG2L_CRU_DMA_STARTING`. Image processing setup selects input, clears resets, initializes AXI banks, obtains CSI virtual channel, configures CSI data type and output mode, enables interrupts, and enables the image converter. IRQ handlers complete the just-written slot, timestamp and sequence buffers, refill the slot, and transition to RUNNING after slot-zero synchronization. STREAMOFF stops the upstream stream, disables CRU hardware, drains FIFO/AXI, frees scratch memory, returns unused buffers, asserts resets, disables the clock, and drops PM.

## Dependencies

The file depends on V4L2/vb2 capture APIs, media pipeline APIs, DMA-contig memory, runtime PM, clocks, resets, CRU register macros, and format helpers from `rzg2l-ip.c`.

## Integration Points

It is the userspace-facing side of the CRU pipeline. It validates links to the internal IP subdevice, calls upstream subdev stream operations, and is selected by `rzg2l-core.c` through SoC-specific `struct rzg2l_cru_info` callbacks.

## Risks

Hardware slot management is concurrency-sensitive and protected by `qlock`; wrong slot detection can complete the wrong buffer. Scratch-buffer capture hides dropped frames but must never be returned to userspace. RZ/G2L and RZ/G3E have different interrupt and current-slot mechanisms, so register map or callback mismatches are high risk. Error paths during STREAMON must unwind PM, clocks, resets, scratch allocation, and queued buffers.

## Test/Build Signals

Build signals include successful composite `rzg2l-cru.o` linkage. Runtime signals include video node registration, media link validation success, vb2 buffer size rejection for undersized buffers, STREAMON reaching RUNNING state, increasing sequence numbers, no invalid memory-bank address errors, clean FIFO/AXI stop on STREAMOFF, and dropped-frame debug logs only when userspace underfeeds buffers.
