# Research: sources/linux/drivers/media/platform/broadcom/bcm2835-unicam.c

## Purpose
This file implements the BCM283x/BCM271x Unicam capture driver. It directly controls the Unicam CSI-2/CCP2 receiver, exposes a media-controller graph with an internal V4L2 subdevice, and registers separate image and embedded-metadata capture video nodes.

## Important APIs/data structures
`struct unicam_device` contains MMIO regions, clocks, V4L2/media devices, async notifier, sensor endpoint, internal subdev state, bus configuration, shared media pipeline state, global lock, and two `struct unicam_node` instances. `struct unicam_node` owns one video device, vb2 queue, DMA queue, current/next buffers, selected format, pad, and dummy buffer. `struct unicam_format_info` maps V4L2 fourcc, media bus code, CSI data type, depth, and optional unpacking mode.

Important operations include `unicam_subdev_pad_ops` for routing, format, and stream enable/disable; `unicam_video_qops` for vb2 queueing; `unicam_ioctl_ops` for image and metadata capture ioctls; and async notifier callbacks that bind the remote sensor and register video nodes.

## Control flow
Probe allocates the device, maps `unicam` and `cmi` resources, gets `lp` and `vpu` clocks, requests the IRQ, enables runtime PM, registers the media and V4L2 devices, initializes the internal subdev, and registers an async notifier for the remote sensor endpoint. Async completion registers image and metadata video nodes and subdev nodes.

Streaming starts at the video-node vb2 layer. `unicam_start_streaming()` starts the media pipeline, discovers which Unicam source pads are active, determines CSI lane count, arms the first buffer, waits until all required nodes are started, resumes runtime PM, and enables streams on the internal subdev. `unicam_sd_enable_streams()` starts metadata DMA if used, configures receiver lanes, packet compare, interrupts, image DMA, packing, VC/DT selection, and then enables the remote sensor stream. Interrupts process frame-end before frame-start to preserve buffer ordering, complete buffers, schedule dummy buffers when user buffers are unavailable, schedule next buffers on frame/line interrupts, and emit `V4L2_EVENT_FRAME_SYNC`.

## Dependencies
The driver depends on platform resources, OF/fwnode graph parsing, clocks, PM runtime, IRQs, DMA coherent allocation, V4L2 async/subdev/media-controller APIs, MIPI CSI-2 data types, videobuf2 DMA-contig, and local register definitions from `bcm2835-unicam-regs.h`.

## Integration points
The OF compatible is `brcm,bcm2835-unicam`, with resources named `unicam` and `cmi`, clocks `lp` and `vpu`, and a required `brcm,num-data-lanes` property. The remote sensor is linked through the media graph. User space interacts through media-controller links, the internal `unicam` subdev, an image node, and a metadata node. Runtime PM raises the VPU clock minimum to avoid FIFO overruns.

## Risks
The buffer scheduler is interrupt-order sensitive and relies on dummy buffers to avoid stopping hardware when user buffers run dry. Image and metadata nodes share one hardware stream and must be synchronized by pipeline start counts. Link validation must match video-node formats to subdev formats, with legacy RGB/BGR exceptions. Lane count negotiation can fail if sensor-reported lanes exceed device-tree limits. Clock-rate requirements are hardware-sensitive; too low a VPU clock can corrupt frames.

## Test/build signals
Build requires `CONFIG_VIDEO_BCM2835_UNICAM` and media-controller/V4L2 subdev support. Runtime signals include media device registration, async sensor bind, creation of image and embedded nodes, valid media links, successful `VIDIOC_STREAMON` for active nodes, frame-sync events, increasing sequence numbers, and `VIDIOC_LOG_STATUS` showing programmed stride, detected resolution, and moving write pointer.
