# Research: sources/linux/drivers/media/pci/tw686x/tw686x-video.c

## Purpose
This file implements the TW686x V4L2 video-capture side: per-channel video device registration, VB2 queue operations, format/standard/input ioctls, V4L2 controls, DMA buffer setup for three DMA modes, frame-rate programming, and video IRQ completion/error recovery.

## Important APIs/Data Structures
`formats[]` exposes UYVY, RGB565, and YUYV 16-bit capture formats. `struct tw686x_video_channel` stores one V4L2 device, one VB2 queue, active P/B buffers, format, standard, frame size, input, sequence, and queue locks. `struct tw686x_dma_ops` selects `memcpy`, contiguous DMA, or scatter-gather behavior with mode-specific `alloc`, `free`, `buf_refill`, VB2 memory ops, hardware DMA mode, and field type.

## Control Flow
`tw686x_video_init()` selects DMA ops, registers the V4L2 device, initializes every channel with NTSC, full frame size, input 0, 30 fps, VB2 queue, controls, and a video device. Queue setup requires at least three buffers. `tw686x_start_streaming()` preloads both hardware P/B slots, calls `tw686x_enable_channel()`, and schedules delayed DMA activation. `tw686x_stop_streaming()` disables the channel and errors queued/active buffers. `tw686x_video_irq()` handles each requested channel, detects signal recovery, FIFO errors, unexpected P/B alternation, completes the current buffer through `tw686x_buf_done()`, and refills the same P/B slot.

## Dependencies
It depends on V4L2 ioctl/file operations, VB2 vmalloc/dma-contig/dma-sg memory backends, PCI DMA APIs, channel registers from `tw686x-regs.h`, and core helpers from `tw686x-core.c`.

## Integration Points
The core calls `tw686x_video_init()`, `tw686x_video_free()`, and `tw686x_video_irq()`. V4L2 userspace integrates through `video_ioctl2`, read, mmap, poll, streaming ioctls, controls, input enumeration, standard detection, and frame interval/size enumeration.

## Risks
The hardware is sensitive to DMA register writes while active, so queue refill behavior differs by DMA mode. SG mode has a fixed 256-entry descriptor limit and 4 KiB maximum entry size. `memcpy` mode copies from coherent DMA buffers into vmalloc VB2 memory, reducing hardware churn at CPU cost. Standard/input/format changes are rejected while the queue is busy, which is necessary for register consistency.

## Test/Build Signals
Builds must resolve all VB2 backends and V4L2 control/ioctl symbols. Runtime signals include one `/dev/video*` per channel, successful buffer allocation in the selected DMA mode, stable P/B alternation, correct frame timestamps/sequences, working brightness/contrast/saturation/hue controls, and no FIFO reset loop during signal recovery.
