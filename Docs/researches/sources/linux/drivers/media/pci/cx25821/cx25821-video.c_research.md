# Research: sources/linux/drivers/media/pci/cx25821/cx25821-video.c

## Purpose
Implements V4L2 video capture and partial video-output registration for cx25821 channels, including vb2 queue operations, DMA start/stop, interrupt completion, format negotiation, standard selection, and controls.

## Important APIs/data structures
- Supported formats are `V4L2_PIX_FMT_Y41P` and `V4L2_PIX_FMT_YUYV`.
- `cx25821_start_video_dma`, `cx25821_video_irq`, `cx25821_video_register`, and `cx25821_video_unregister` are cross-file entry points.
- `cx25821_video_qops` defines vb2 queue lifecycle operations.
- `video_ioctl_ops` and `video_out_ioctl_ops` define V4L2 capture/output ioctls.
- V4L2 controls map brightness, contrast, saturation, and hue to Medusa setters.

## Control flow
Registration sets NTSC default state, initializes the device spinlock, loops channels except audio channel 8, creates controls for capture channels, initializes channel dimensions/format/queue state, sets up vb2 queues for capture, copies a template video device, and registers it. Buffer preparation validates plane size, sets payload, computes bytes-per-line, and builds a RISC program according to field layout. Queueing links buffers by patching prior RISC jump targets. Streaming starts DMA from the first active buffer; stopping disables DMA and completes all active buffers with error. IRQ handling acknowledges channel status, dumps on opcode error, and on RISC1 marks the first active buffer done with timestamp and sequence. Format ioctls constrain widths to 176/352/720 and heights by video standard; standard changes update Medusa programming.

## Dependencies
Depends on V4L2/vb2 DMA-SG APIs, `cx25821-video.h`, core RISC/SRAM helpers, Medusa setters, and MMIO register macros from local headers.

## Integration points
Called by core device setup and teardown. Core IRQ dispatch passes per-channel status to `cx25821_video_irq`. Medusa video code applies hardware standard, resolution, and control changes.

## Risks
`vidioc_s_fmt_vid_cap` programs pixel format and resolution using `SRAM_CH00` rather than the current channel id, so nonzero channels may not be updated correctly. Output devices are registered but output queues are not initialized in the same way as capture queues. `cx25821_start_streaming` assumes at least one active buffer. PCI interrupt unregister clears only bit 0 via `cx_clear(PCI_INT_MSK, 1)`.

## Test/build signals
Build requires vb2 DMA-SG and V4L2 ioctl support. Runtime signals are registered video nodes, successful `VIDIOC_QUERYCAP`, buffer streaming with frame completion interrupts, valid timestamps/sequences, correct PAL/NTSC format sizing, and working V4L2 controls.
