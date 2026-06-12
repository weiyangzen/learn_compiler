# Research: sources/linux/drivers/staging/media/imx/imx-media-csc-scaler.c

## Purpose

`imx-media-csc-scaler.c` provides the i.MX IPUv3 Image Converter post-processor as a V4L2 mem2mem video device. It performs color-space conversion, scaling, crop/compose, rotation, and horizontal/vertical flips between an output queue and a capture queue.

## Important APIs and Data Structures

`struct ipu_csc_scaler_priv` is the device-level object containing the `imx_media_video_dev`, mem2mem device, media device pointer, physical device, and mutex. `struct ipu_csc_scaler_ctx` is per-open-file state with a V4L2 file handle, two `ipu_csc_scaler_q_data` queues, an `ipu_image_convert_ctx`, controls, current rotation mode, and sequence counter.

The public API is `imx_media_csc_scaler_device_init()`, `imx_media_csc_scaler_device_register()`, and `imx_media_csc_scaler_device_unregister()`. The V4L2 mem2mem callbacks are `device_run()` and `job_abort()`, with `ipu_ic_pp_complete()` completing source and destination buffers.

## Control Flow

The media device completion path creates this device after normal i.MX media registration. Device initialization allocates private state and a `video_device`, initializes `v4l2_m2m_dev`, and registers the node as `VFL_DIR_M2M`. Opening the device allocates a context, initializes V4L2 fh state, creates output and capture queues through `v4l2_m2m_ctx_init()`, installs hflip/vflip/rotate controls, and initializes both queues to a 720x576 YUV420 default.

Format ioctls use `ipu_image_convert_adjust()` to normalize dimensions, bytesperline, and sizeimage for the active rotation mode. Output colorimetry is accepted and propagated to the capture queue; capture colorimetry is not independently set. Selection ioctls maintain a crop rectangle on the output queue and compose rectangle on the capture queue, with width aligned to an 8-pixel multiple.

Streaming begins only after both queues are streaming. `ipu_csc_scaler_start_streaming()` builds input/output `ipu_image` descriptors, prepares an IPU image converter context for `IC_TASK_POST_PROCESSOR`, and installs `ipu_ic_pp_complete()` as the completion callback. `device_run()` gets the next source/destination buffers, allocates an `ipu_image_convert_run`, fills DMA addresses from vb2, and queues the conversion. Completion copies metadata, assigns sequence numbers, completes both buffers, finishes the mem2mem job, and frees the run object.

## Dependencies

The driver depends on V4L2 mem2mem, V4L2 controls/events/ioctls, videobuf2 DMA-contiguous memory, `video/imx-ipu-v3.h`, and `video/imx-ipu-image-convert.h`. It uses the media controller only indirectly through the parent `imx_media_dev` and IPU pointer `md->ipu[0]`.

## Integration Points

`imx-media-dev.c` creates and registers the scaler during probe completion after all async subdevices are available. Userspace sees it as a standalone mem2mem video device, not as a media graph entity connected to the capture pipelines. It reuses the common i.MX pixel-format enumeration helpers from `imx-media-utils.c`.

## Risks

The file uses IPU 0 from `priv->md->ipu[0]`; systems where only IPU 1 is active may need careful validation. Rotation control changes can alter queue formats and are rejected only if the affected queue is busy. Error paths remove queued buffers and mark them queued or error depending on phase, so behavior around partial stream startup should be tested. `ipu_image_from_q_data()` appears to assign the default quantization mapping into `ycbcr_enc` when `quantization` is default, which is suspicious and could produce wrong colorimetry.

The inspected source also contains a duplicate declaration line before the ioctl-ops block in this subset view, which is a build-risk signal if present in the actual compilation unit.

## Test and Build Signals

Build coverage requires the IPUv3 image-convert support and V4L2 mem2mem support. Runtime checks should include node registration, `VIDIOC_ENUM_FMT`, output/capture `S_FMT`, crop/compose selection, hflip/vflip/rotate controls, MMAP and DMABUF queueing, successful source/destination buffer completion, abort paths, and streamoff with queued buffers. Compiler diagnostics around duplicate declarations or malformed initializer sections should be treated as high-signal failures.
