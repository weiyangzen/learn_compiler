# Research: sources/linux/drivers/media/platform/marvell/mcam-core.c

## Purpose
This file implements the shared Marvell camera controller core used by Cafe and MMP platform drivers. It owns V4L2 video-device registration, async sensor binding, format negotiation, vb2 queues, controller register programming, DMA buffer modes, frame IRQ completion, sensor master clock handling, and suspend/resume behavior.

## Important APIs/Data Structures
- Module parameters control vmalloc DMA allocation timing, DMA buffer count and size, vertical flip, and buffer mode override.
- `mcam_format_struct` maps V4L2 pixel formats to media-bus codes, bytes per pixel, and planar state.
- `mcam_dma_desc` and `mcam_vb_buffer` model Armada SG descriptors and vb2 buffers.
- Internal state flags track valid frame buffers, DMA activity, configuration need, single-buffer fallback, SG restart, and SOF state.
- Main exported APIs are `mccic_register()`, `mccic_irq()`, `mccic_shutdown()`, `mccic_suspend()`, and `mccic_resume()`.
- Main callback tables include `mcam_vb2_ops`, `mcam_vb2_sg_ops`, `mcam_v4l_ioctl_ops`, `mcam_v4l_fops`, `mcam_v4l_template`, `mccic_notify_ops`, and `mclk_ops`.

## Control Flow
Platform glue initializes `struct mcam_camera` and calls `mccic_register()`, which validates buffer mode, initializes state and defaults, registers the async notifier, registers an `mclk` clock, and optionally preallocates vmalloc-mode DMA buffers. When a sensor binds, the core resets it, initializes vb2, clones the video-device template, and registers the capture node.

On stream-on, vb2 either waits for queued buffers or calls `mcam_read_setup()`. That path configures the sensor and controller if needed, configures DMA mode, enables MIPI or parallel input, enables frame IRQs, and starts the controller. IRQs enter through the platform driver and call `mccic_irq()`, which tracks SOF/EOF, stops SG mode between frames, and dispatches frame completion to vmalloc, DMA-contig, or DMA-SG handlers. Stream-off stops DMA, disables IRQs, and returns queued buffers as errors.

## Dependencies
- Linux DMA mapping, vmalloc, clk provider, runtime PM, workqueue, list, wait, and MMIO APIs.
- V4L2 device/ioctl/ctrl/event/subdev APIs and videobuf2 vmalloc, DMA-contig, and DMA-SG backends.
- Register definitions and `struct mcam_camera` from `mcam-core.h`.

## Integration Points
- Cafe and MMP platform drivers supply MMIO base, chip ID, buffer mode, bus type, clocks, DPHY data, and optional platform power/DPHY callbacks.
- Sensor integration is through V4L2 async notifier callbacks and `sensor_call()` for reset, init, power, format, frame sizes, frame intervals, and controls.
- User space integrates through a single V4L2 capture device with read, mmap, streaming, format, input, parm, frame-size, frame-interval, event, and optional debug-register ioctls.

## Risks
- Three buffer modes have different lifetime and underrun behavior; regressions can be mode-specific.
- SG mode deliberately stops the controller at SOF and restarts after descriptor replacement, so races around SOF/EOF and suspend/resume are high risk.
- `mcam_ctlr_stop_dma()` uses a long fixed sleep and only logs if DMA remains active.
- Shared module parameters can override platform-selected buffer mode and flip behavior globally.
- The sampled source contains malformed-looking comment delimiters around the clock section, so compile coverage is a necessary build signal.

## Test/Build Signals
- Build with both `CONFIG_VIDEO_CAFE_CCIC` and `CONFIG_VIDEO_MMP_CAMERA`, including configurations that enable each vb2 backend.
- Runtime tests should cover sensor bind/unbind, open/last-release power transitions, stream-on with empty queues, stream-off, suspend/resume while streaming, and each buffer mode.
- Frame tests should verify sequence numbers, bytesused, planar YUV base programming, and SG restart when buffers arrive late.
