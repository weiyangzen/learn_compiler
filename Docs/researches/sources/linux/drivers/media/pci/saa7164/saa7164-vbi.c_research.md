# Research: sources/linux/drivers/media/pci/saa7164/saa7164-vbi.c

## Purpose
This file implements the V4L2 VBI capture device for SAA7164 analog ports. It mirrors the encoder read-buffer model but captures raw VBI lines and delegates tuner/input/standard/frequency control to the paired encoder port.

## Important APIs/data structures
- `saa7164_vbi_register()` allocates and registers a `VFL_TYPE_VBI` video device.
- `saa7164_vbi_unregister()` unregisters or releases that video device.
- `saa7164_vbi_start_streaming()` allocates buffers, configures firmware VBI format, and transitions acquire/pause/run.
- `saa7164_vbi_stop_streaming()` transitions pause/acquire/stop, resets queues, and frees buffers.
- `saa7164_vbi_fmt()` reports fixed NTSC VBI format parameters.
- `fops_read()` and `fops_poll()` lazily start streaming and read data from software buffers.

## Control flow
Registration verifies firmware `BARLocation`, allocates a VBI video device, sets `port->enc_port` to the paired encoder port (`port->nr - 2`), and registers it. Read/poll first initialize VBI state from the encoder port width, height, and norm, allocate one DMA buffer per hardware slot plus a configurable software queue, configure buffer tables, call `saa7164_api_set_vbi_format()`, and transition the firmware state machine. Core IRQ work copies DMA contents into `list_buf_used`; reads copy to userspace and recycle buffers.

## Dependencies
The file depends on V4L2 VBI APIs, shared encoder helper functions declared in `saa7164.h`, SAA7164 buffer helpers, and firmware API calls for DIF initialization, VBI format negotiation, and state transitions. It also depends on `saa7164-core.c` for IRQ work and histogram updates.

## Integration points
`saa7164-core.c` registers VBI ports according to board table entries and schedules the VBI work handler on VBI interrupts. `saa7164-encoder.c` owns the paired analog controls; VBI standard/input/frequency ioctls call into encoder helpers through `enc_port`.

## Risks
The VBI format is marked NTSC-specific and hardcodes samples, line counts, and field starts, so PAL or other standards are not fully represented despite shared norm APIs. `saa7164_vbi_buffers_alloc()` return value is ignored by start. Registration failure after video-device allocation has a TODO noting a leak risk. `fops_poll()` can block waiting for data, which is unusual for poll semantics. Queue checks are sometimes done without holding `dmaqueue_lock`.

## Test/build signals
Build requires V4L2 VBI support. Runtime success includes `registered device vbiN [vbi]`, valid `VIDIOC_G_FMT_VBI_CAP`, successful reads after interrupts, and no "No supported VBI format" or transition errors. Tests should verify paired encoder control propagation, nonblocking reads, last-reader close cleanup, and behavior when VBI buffers are exhausted.
