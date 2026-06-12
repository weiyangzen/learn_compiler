# Research: sources/linux/drivers/media/platform/via/via-camera.c

## Purpose
This file implements the VIA Chrome integrated camera controller V4L2 driver. It manages an OV7670-style sensor, VIA framebuffer-backed capture buffers, V4L2/vb2 device operations, threaded interrupt completion, power management, and platform-driver probe/remove.

## Important APIs/Data Structures
- `struct via_camera` stores V4L2 device state, control handler, video device, sensor subdev, VIA framebuffer device pointers, GPIOs, MMIO/fb memory, capture buffer offsets, vb2 queue, pending buffer list, formats, and state flags.
- `struct via_buffer` wraps `vb2_v4l2_buffer` with a queue node.
- `via_formats[]` currently exposes YUYV with `MEDIA_BUS_FMT_YUYV8_2X8`.
- vb2 callbacks are grouped in `viacam_vb2_ops`.
- V4L2 file ops are grouped in `viacam_fops`, and ioctls in `viacam_ioctl_ops`.
- `viacam_probe()` and `viacam_remove()` provide platform-driver lifecycle.

## Control Flow
Probe validates reserved framebuffer memory and MMIO, refuses OLPC serial-port conflicts unless overridden, allocates `struct via_camera`, registers a V4L2 device/control handler, sets DMA mask, enables capture-port registers, acquires power/reset GPIOs, powers the sensor, creates the OV7670 I2C subdev, requests a shared threaded IRQ, initializes the vb2 DMA-SG queue, registers the video device, registers PM hooks, and powers the sensor down until open. Open requests VIA framebuffer DMA, powers the sensor, and marks configuration needed. Streaming configures the sensor and controller if needed, adds a CPU latency QoS request, and starts the capture engine. The quick IRQ clears hardware status and wakes the threaded handler, which copies the completed framebuffer capture buffer into the queued vb2 scatterlist and completes it. Stop streaming removes QoS, disables the engine, and returns queued buffers as errors.

## Dependencies
The file depends on V4L2 core, vb2 DMA-SG memory operations, OV7670 media configuration, GPIO descriptors, PCI config access, VIA framebuffer/core APIs, VIA I2C adapter discovery, interrupt handling, PM QoS, and controller register definitions from the included local header. This report did not inspect that local header because it was not in the requested file list.

## Integration Points
The module aliases `platform:viafb-camera` and registers a `platform_driver` named `"viafb-camera"`. It expects `struct viafb_dev` in `pdev->dev.platform_data`, uses VIA framebuffer reserved memory as the controller capture target, and exposes a V4L2 capture node named `"via-camera"`. Kconfig and Makefile in the same requested set enable this file through `CONFIG_VIDEO_VIA_CAMERA`.

## Risks
The driver uses a global `via_cam_info`, so it is effectively single-instance. Capture buffers live in framebuffer memory and are copied out with `viafb_dma_copy_out_sg()`, which makes reserved memory sizing and DMA availability critical. The code has OLPC-specific GPIO, serial-port, I2C port, and register assumptions. Streaming relies on CPU latency QoS to avoid corrupted DMA transfers in deeper sleep states. The probe path assigns `ret = vb2_queue_init(vq)` but does not check it before proceeding to video registration, so vb2 init failure handling is a risk.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_VIDEO_VIA_CAMERA` and its selected `VIDEOBUF2_DMA_SG` support. Runtime signals include platform probe, sensor detection on the expected VIA I2C port, video node registration, successful YUYV capture between QCIF and VGA, interrupt-driven buffer completion, suspend/resume recovery, and clean teardown on module removal.
