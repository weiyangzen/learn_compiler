# Research: sources/linux/drivers/staging/media/deprecated/atmel/atmel-isc-base.c

## Purpose
`atmel-isc-base.c` implements the shared V4L2/videobuf2 engine for deprecated Atmel ISC and Microchip XISC camera controllers. It handles format negotiation, pipeline programming, DMA queueing, streaming, interrupts, async sensor binding, video-device registration, and auto white balance.

## Important APIs/data structures
- Exported symbols: `atmel_isc_interrupt`, `atmel_isc_async_ops`, `atmel_isc_subdev_cleanup`, `atmel_isc_pipeline_init`, and `atmel_isc_regmap_config`.
- `isc_vb2_ops`, `isc_ioctl_ops`, and `isc_fops` define buffer queue, V4L2 ioctl, and file operation behavior.
- `struct isc_device`, `struct fmt_config`, `struct isc_ctrls`, and `struct isc_format` from `atmel-isc.h` are the main state carriers.
- AWB controls include standard V4L2 auto/do-white-balance controls plus custom per-channel gain and offset controls.

## Control flow
Platform probes initialize `struct isc_device`, then register async notifiers using `atmel_isc_async_ops`. When a sensor binds and async completion runs, the base code registers subdev nodes, initializes vb2, discovers sensor media-bus formats, sets a default format, initializes controls, and registers the video node. Userspace format calls run through `isc_try_fmt()` and `isc_set_fmt()`, which choose sensor format, validate requested output, configure RLP/DMA and pipeline bits, and update the active configuration. Streaming starts by enabling the sensor, runtime-resuming the controller, programming PFE/RLP/DMA/pipeline/histogram registers, enabling DMA interrupts, and starting DMA on the first queued buffer. The interrupt handler completes current vb2 buffers, starts the next DMA buffer, signals stop completion, and schedules AWB histogram work. Stop streaming waits for the current frame, disables interrupts/runtime PM/sensor streaming, and returns active buffers.

## Dependencies
The file depends on Linux platform, PM runtime, regmap, OF graph/fwnode, V4L2 core/subdev/controls/events/ioctls, vb2 DMA-contig, and local `atmel-isc-regs.h`/`atmel-isc.h`. Product-specific hooks in `struct isc_device` must be filled by SAMA5D2 or SAMA7G5 wrappers before the base paths run.

## Integration points
Platform files call exported base helpers and provide register offsets, format tables, gamma tables, maximum dimensions, and product-specific config hooks. Sensor subdevices bind through V4L2 async notifiers. Userspace interacts through the registered V4L2 video node and vb2 buffer ioctls.

## Risks
Format negotiation is complex and depends on sensor-supported mbus codes, the `sensor_preferred` module parameter, and product pipeline masks. AWB work races are mitigated by `awb_mutex` and `awb_lock`, but changes can easily reintroduce DMA/profile update races. Error paths in async completion and streaming must preserve buffer ownership and runtime PM balance. The driver is deprecated, so long-term maintenance risk is high.

## Test/build signals
Build with `CONFIG_VIDEO_ATMEL_ISC_BASE` and both platform drivers is the first signal. Runtime validation includes successful async sensor bind, `/dev/video*` registration, `VIDIOC_ENUM_FMT`/`TRY_FMT`/`S_FMT` behavior, vb2 streaming with completed buffers, interrupt handling without timeouts, and AWB controls updating only for RAW Bayer streams.
