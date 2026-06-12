# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_histo.h

## Purpose
This header declares the shared histogram/statistics entity and buffer API for VSP1 HGO and HGT.

## Important APIs/data structures
`struct vsp1_histogram_buffer` wraps a V4L2 vb2 buffer, queue link, and CPU address. `struct vsp1_histogram` embeds `struct vsp1_entity`, metadata `video_device`, media pad, metadata size/format, queue lock, vb2 queue, IRQ queue, wait queue, and readout flag. `HISTO_PAD_SINK` and `HISTO_PAD_SOURCE` define the subdevice layout.

## Control flow
The structure is initialized by `vsp1_histogram_init()`, used by block-specific frame-end handlers to get/complete buffers, and destroyed through `vsp1_histogram_destroy()`.

## Dependencies
It depends on Linux list/mutex/spinlock, media entity, V4L2 video device, vb2 V4L2 buffers, and `vsp1_entity.h`.

## Integration points
HGO and HGT embed this structure. The media graph links histogram subdev source pads to the contained metadata video device.

## Risks
The readout flag and IRQ queue are shared with interrupt context. Users must call get/complete in pairs or streamoff can wait indefinitely for `readout` to clear.

## Test/build signals
Build signals are successful use by HGO/HGT. Runtime signals include proper metadata buffer queuing and completion under frame-end interrupts.
