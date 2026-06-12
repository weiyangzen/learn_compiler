# Research: sources/linux/drivers/media/pci/cx88/cx88-vbi.c

## Purpose
`cx88-vbi.c` implements V4L2 VBI capture support for cx8800 analog video devices. It describes the raw VBI format for NTSC/PAL-like norms, prepares vb2 buffers with cx88 RISC DMA programs, starts/stops SRAM channel 24, and exposes vb2 queue operations.

## Important APIs/Data Structures
- `cx8800_vbi_fmt()` is used for get/try/set VBI format ioctls.
- `cx8800_stop_vbi_dma()` and `cx8800_restart_vbi_queue()` are exported through `cx88.h`.
- `const struct vb2_ops cx8800_vbi_qops` is consumed by `cx88-video.c`.
- `struct cx88_buffer`, `struct cx88_dmaqueue`, and `struct cx8800_dev` carry the active VBI queue and per-buffer RISC memory.

## Control Flow
The format path fills `struct v4l2_vbi_format` based on `core->tvnorm`, using 12 NTSC lines or 18 PAL lines per field and a fixed line length of 2048. `queue_setup()` sizes one plane for two fields. `buffer_prepare()` checks plane size, sets payload, and builds a RISC program covering both fields. `buffer_queue()` links buffers into the active queue and patches the previous RISC jump to chain to the new buffer. Streaming starts by programming SRAM channel 24, VBI control registers, counters, interrupts, capture bits, and DMA enable. Stop clears DMA/capture/interrupt bits and completes all queued buffers with error.

## Dependencies
This file depends on `cx88.h`, V4L2/VBI constants, videobuf2 DMA-sg, cx88 RISC helpers, cx88 SRAM helpers, and video interrupt wakeup from `cx88-video.c`.

## Integration Points
`cx88-video.c` registers the VBI video device, assigns `cx8800_vbi_qops` to `dev->vb2_vbiq`, routes VBI ioctls to `cx8800_vbi_fmt()`, and wakes `dev->vbiq` from `cx8800_vid_irq()` when `vbi_risc1` fires. Suspend/resume calls stop/restart helpers from this file.

## Risks
VBI sizing depends on `core->tvnorm`; changing norms while queues are active is blocked in video format paths but must remain coordinated. RISC jump patching assumes prepared buffers have valid `risc.cpu`/`risc.jmp`. Stop paths clear some video DMA bits in both VBI and video code, so bit masks must not accidentally disable a still-active capture path. Unsupported or unusual TV standards receive only the default non-525 behavior.

## Test/Build Signals
Build coverage appears through cx88 video objects. Runtime signals are successful `/dev/vbi*` registration, valid `VIDIOC_G_FMT` VBI geometry, `vbi_risc1` wakeups, and correct buffer delivery via streaming/read paths. Tests should cover NTSC and PAL norms, stream start/stop, suspend/resume restart, and concurrent video/VBI capture.
