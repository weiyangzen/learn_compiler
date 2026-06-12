# Research: sources/linux/drivers/media/platform/aspeed/aspeed-video.c

## Purpose
This file implements the ASPEED Video Engine V4L2 capture driver for AST2400, AST2500, and AST2600 SoCs. It captures host VGA or BMC graphics input, detects DV timings, compresses frames into standard JPEG or ASPEED JPEG, and exposes a single `V4L2_BUF_TYPE_VIDEO_CAPTURE` node backed by videobuf2 DMA-contiguous buffers.

## Important APIs/data structures
Key state is held in `struct aspeed_video`, including MMIO base, clocks, reset, SCU/GFX regmaps, V4L2 device/control/video objects, vb2 queue, buffer list, detected/active timings, compression settings, DMA work buffers, and state flags. `struct aspeed_video_buffer` wraps `vb2_v4l2_buffer`; `struct aspeed_video_addr` tracks coherent DMA allocations for source, JPEG header, and BCD buffers. Platform variants are described by `struct aspeed_video_config`.

The driver registers V4L2 ioctls through `aspeed_video_ioctl_ops`, vb2 queue callbacks through `aspeed_video_vb2_ops`, and controls through `aspeed_video_ctrl_ops`. Custom controls are `V4L2_CID_ASPEED_HQ_MODE` and `V4L2_CID_ASPEED_HQ_JPEG_QUALITY`; standard JPEG quality and chroma subsampling controls update hardware compression state.

## Control flow
Probe maps registers, reads OF match data, initializes clocks/reset/IRQ/reserved DMA, allocates the JPEG table, initializes V4L2/vb2/control state, and registers the video device. Open starts the engine for the first file handle: clocks are enabled, registers initialized, resolution detected, and format/timing state updated. Streaming calls `aspeed_video_update_regs()` and `aspeed_video_start_frame()`, which programs the compressed output address from the first queued vb2 buffer and triggers capture/compression.

Interrupt handling recognizes mode-detect watchdog, mode-detect complete, and compression-complete events. Resolution changes reset the engine, fail outstanding buffers, and schedule delayed resolution work. Compression completion marks the active buffer done, updates payload size from the hardware size register, swaps source buffers for ASPEED JPEG mode, and starts another frame if streaming continues. Stop waits for `VIDEO_FRAME_INPRG` to clear and resets/reinitializes hardware on timeout.

## Dependencies
The file depends on Linux platform, OF, clocks, resets, IRQs, DMA coherent allocation, reserved memory, regmap syscon access, V4L2 core, V4L2 controls, DV timings, videobuf2 DMA-contig, debugfs, and ASPEED-specific UAPI controls from `<uapi/linux/aspeed-video.h>`.

## Integration points
Device-tree compatible strings bind AST2400/AST2500/AST2600 variants. The optional `aspeed,scu` and `aspeed,gfx` phandles integrate input switching and AST2600 DPLL source control. The video node exposes JPEG/AJPG capture, DV timing ioctls, source-change events, read/mmap/dmabuf vb2 access, and optional debugfs performance/status reporting.

## Risks
The driver has timing-sensitive interactions with mode detection, resolution-change work, and compression interrupts. Loss of signal or hardware busy states can fail frame starts. Source buffer sizing and the AST2500 width-alignment workaround are important for DMA correctness. The standard JPEG path deliberately keeps the last queued buffer live when it is the only buffer, which is subtle for buffer lifetime and latency. Error paths must free coherent buffers and unprepare clocks consistently.

## Test/build signals
Build coverage requires the ASPEED media driver Kconfig context and V4L2/vb2 dependencies. Useful runtime signals include successful probe logs, video node registration, IRQ delivery, `VIDIOC_QUERY_DV_TIMINGS`, `VIDIOC_STREAMON/STREAMOFF`, source-change events after resolution changes, valid JPEG payload sizes, and debugfs frame-duration/FPS counters when `CONFIG_DEBUG_FS` is enabled.
