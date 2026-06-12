# Research: sources/linux/drivers/media/pci/cx88/cx88-video.c

## Purpose
`cx88-video.c` is the V4L2 PCI function #0 driver for cx2388x analog video, VBI, and radio devices. It registers `/dev/video*`, `/dev/vbi*`, and optional `/dev/radio*`, owns analog capture DMA on SRAM channel 21, handles video/VBI IRQs, exposes V4L2 controls and ioctls, and coordinates tuner/audio/input state.

## Important APIs/Data Structures
- `formats[]` maps V4L2 pixel formats to cx88 color format values and bit depth.
- `struct cx88_ctrl` plus `cx8800_vid_ctls[]`/`cx8800_aud_ctls[]` define register-backed V4L2 controls.
- Exported helpers are `cx88_video_mux()`, `cx88_querycap()`, `cx88_enum_input()`, and `cx88_set_freq()`.
- `struct cx8800_dev` holds video, VBI, and radio `video_device`s, vb2 queues, DMA queues, PCI state, and current format.
- `video_ioctl_ops`, `vbi_ioctl_ops`, and `radio_ioctl_ops` define the V4L2 surface.

## Control Flow
PCI probe allocates `cx8800_dev`, enables PCI and 32-bit DMA, obtains the shared `cx88_core`, requests the shared IRQ, creates audio/video control handlers, instantiates audio/RTC/IR helper subdevices where needed, initializes default NTSC/input/format state, initializes video and VBI vb2 queues, registers video/VBI/radio devices, and starts the TV audio thread for tuner boards. Video streaming prepares scatter-gather buffers into field-aware RISC programs, chains active buffers by patching RISC jumps, programs SRAM channel 21 plus scaling/color/capture registers, and wakes buffers from `cx8800_vid_irq()` using `MO_VIDY_GPCNT`. VBI wakeups are handled by the same IRQ path. Ioctls cover format negotiation, input selection, tuner/frequency access, standard selection, control events, and optional debug register access. Remove stops audio/IR, shuts down hardware, unregisters devices, releases IRQ/PCI, and drops the core reference. Suspend stops active DMA and IR, while resume resets hardware, restarts IR, and restarts active queues.

## Dependencies
The file depends on `cx88.h`, `cx88-vbi.c` queue ops, cx88 core reset/scale/SRAM/RISC helpers, V4L2 core/ioctl/event/control APIs, videobuf2 DMA-sg, PCI/IRQ/DMA APIs, kernel kthreads, I2C subdevice helpers, and optional WM8775/tvaudio/RTC/IR modules.

## Integration Points
`cx88-video.c` is the central analog integration layer: it calls `cx88_set_tvaudio()`, `cx88_newstation()`, `cx88_get_stereo()`, and `cx88_set_stereo()`; uses `call_all()` to reach tuners/audio subdevices; checks `core->dvbdev->vb2_mpegq` before changing capture format; exposes `core->v4ldev` for Blackbird busy checks; delegates common IRQ bits to `cx88_core_irq()`; and uses VBI ops from `cx88-vbi.c`.

## Risks
The driver has tight coupling between shared `cx88_core` state and function-specific devices, so format/input/frequency changes must respect active queues across video, VBI, and MPEG. Register masks for video and VBI DMA overlap in `MO_VID_DMACNTRL` and `VID_CAPTURE_CONTROL`. Control writes include special cases for saturation, sharpness, shadowed audio registers, and WM8775 mirroring. Probe has many staged resources, so cleanup ordering is important. Suspend/resume contains FIXME comments around full hardware reinitialization.

## Test/Build Signals
Build coverage comes from the cx8800 PCI driver module. Runtime signals include PCI probe logs, registered V4L2 node names, working `v4l2-ctl --all`, valid format enumeration, capture streaming/read delivery, tuner frequency changes, input switching, VBI streaming, radio node registration where applicable, no `video risc op code error`, and successful suspend/resume while streaming.
