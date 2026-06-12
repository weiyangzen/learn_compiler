# Research: sources/linux/samples/v4l/v4l2-pci-skeleton.c

## Purpose
Provide a template PCI video capture driver using V4L2, controls, and videobuf2.

## Important APIs/Data Structures
`struct skeleton` owns PCI, `v4l2_device`, `video_device`, control handler, format/standard/timings state, `vb2_queue`, and queued buffers. `struct skel_buffer` wraps `vb2_v4l2_buffer`. Important tables include `skel_timings_cap`, `skel_qops`, `skel_ioctl_ops`, and `skel_fops`.

## Control Flow
Probe enables PCI, sets DMA mask, allocates state, requests IRQ, initializes default timings/standard/format, registers V4L2 device, creates controls, initializes vb2 queue, registers the video node, and stores driver data. IOCTL handlers validate and update formats, standards, timings, and input selection while blocking changes when buffers are active. Streaming queues buffers, starts/stops DMA placeholders, and returns buffers on stop. Remove unregisters video/V4L2 state and disables PCI.

## Dependencies
Depends on PCI, V4L2 core, V4L2 controls/events, videobuf2, and contiguous DMA memory ops.

## Integration Points
Shows how PCI device lifetime, V4L2 ioctl operations, control handlers, vb2 queue operations, and IRQ-driven buffer completion fit together.

## Risks
Many hardware-specific paths are `TODO`, including PCI IDs, DMA programming, interrupt handling, standard/timing detection, and control application. The skeleton is not a functional capture driver without those pieces.

## Test/Build Signals
Builds with `CONFIG_VIDEO_PCI_SKELETON`; runtime signal after real hardware completion would be a registered `/dev/video*` node and working vb2 streaming.
