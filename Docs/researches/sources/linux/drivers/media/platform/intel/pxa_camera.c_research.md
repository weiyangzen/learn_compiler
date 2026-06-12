# Research: sources/linux/drivers/media/platform/intel/pxa_camera.c

## Purpose
This file implements the V4L2 capture host driver for the PXA27x Quick Capture Interface. It binds a sensor through platform data or firmware graph data, translates sensor media-bus formats into capture formats, configures QCI registers, and streams frames through DMAengine-backed videobuf2 scatter-gather buffers.

## Important APIs/Data Structures
- Hardware register constants cover `CICR*`, `CISR`, `CIFR`, `CITOR`, and `CIBR*` QCI registers.
- Format modeling uses `pxa_mbus_packing`, `pxa_mbus_order`, `pxa_mbus_layout`, `pxa_mbus_pixelfmt`, and `pxa_mbus_lookup`.
- `pxa_camera_format_xlate` maps sensor media-bus codes to host pixel formats.
- `pxa_buffer` wraps `vb2_v4l2_buffer` plus DMA descriptors, cookies, scatterlists, per-plane sizes, and active-DMA channel state.
- `pxa_camera_dev` owns V4L2 device state, async notifier, vb2 queue, sensor pointer, clock, MMIO base, IRQ, three DMA channels, platform flags, locks, queued buffers, and saved suspend registers.
- Main callback tables are `pxac_vb2_ops`, `pxa_camera_fops`, `pxa_camera_ioctl_ops`, `pxa_camera_sensor_ops`, and the `pxa_camera_driver` platform driver.

## Control Flow
Probe allocates state, gets the clock and MMIO resource, registers the V4L2 device, builds the async sensor match from platform data or OF graph, requests three DMA channels, configures DMA source addresses, activates clocks/register defaults, requests the QCI IRQ, and registers the async notifier. When the sensor binds, the driver builds the format translation table, powers the sensor, sets an initial format, initializes vb2, and registers the video device.

Streaming queues vb2 buffers, splits their SG table into Y/U/V channel segments, submits DMA descriptors, and starts capture on stream-on. The QCI EOF IRQ masks further EOF interrupts and schedules bottom-half work to reset FIFOs and start DMA for the active buffer. DMA callbacks clear the buffer's active channel bits, complete buffers when all required channels finish, detect FIFO overrun, and restart capture if the hot-chained DMA tail was missed.

## Dependencies
- Linux platform, clock, DMAengine, PXA DMA, OF graph, and workqueue APIs.
- V4L2 async, subdev, fwnode, ioctl, event, and control APIs.
- videobuf2 DMA-SG memory operations and `sg_split()`.
- Platform data from `linux/platform_data/media/camera-pxa.h`.

## Integration Points
- Sensor integration uses `v4l2_async_nf_add_i2c()` or `v4l2_async_nf_add_fwnode_remote()` plus `sensor_call()` for pad format, power, bus config, and optional skip-top-lines control.
- User space integrates through one capture video node with read, poll, mmap, standard vb2 ioctls, format ioctls, input ioctls, and optional advanced register debug.
- Hardware integration centers on QCI register programming in `pxa_camera_setup_cicr()` and DMAengine channels named `CI_Y`, `CI_U`, and `CI_V`.

## Risks
- The file is sensitive to DMA hot-chaining races; `pxa_camera_check_link_miss()` exists specifically to restart capture after a missed tail link.
- Multi-plane YUV422P is represented as one vb2 plane split into three DMA channel regions, so size and alignment errors can corrupt plane boundaries.
- Sensor bus flags must match platform capabilities; unsupported role or data polarity is rejected at stream configuration.
- Only progressive fields are supported; interlaced sensor output is rejected during try-format.
- The sampled source shows a malformed-looking format-table region near the early `pxa_mbus_layout` area, so compile coverage is important for this subset.

## Test/Build Signals
- Build with `CONFIG_VIDEO_PXA27x` and `COMPILE_TEST` to validate object dependencies.
- Runtime signals include successful async sensor bind, `/dev/video*` registration, DMA channel acquisition for `CI_Y`, `CI_U`, and `CI_V`, and clean stream-on/stream-off.
- Format tests should cover packed YUYV/UYVY variants, planar `V4L2_PIX_FMT_YUV422P`, Bayer/grey pass-through formats, and busy-queue `-EBUSY` behavior.
