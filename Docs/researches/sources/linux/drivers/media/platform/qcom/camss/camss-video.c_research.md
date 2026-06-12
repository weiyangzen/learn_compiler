# Research: sources/linux/drivers/media/platform/qcom/camss/camss-video.c

## Purpose

This file implements the CAMSS V4L2 capture video node. It converts VFE media-bus formats into multi-planar pixel formats, owns vb2 queue operations, exposes capture ioctls, starts and stops the upstream media pipeline, and registers/unregisters `video_device` instances.

## Important APIs/Data Structures

- `msm_video_register()` initializes vb2, media pads, default format, V4L2 file/ioctl ops, and registers the video node.
- `msm_video_unregister()` unregisters the vb2-backed video device while preserving CAMSS reference-count behavior.
- `struct camss_video` stores `vb2_queue`, `video_device`, media pad, active format, `camss_video_ops`, locks, format table, bytes-per-line alignment, and line-based mode.
- `struct camss_buffer` embeds `vb2_v4l2_buffer` plus DMA addresses for up to three planes.
- `msm_video_vb2_q_ops` connects queue setup, buffer init/prepare/queue, prepare/start/stop/unprepare streaming.
- `msm_vid_ioctl_ops` exposes querycap, enum format/frame sizes, get/set/try format, buffer ioctls, streaming ioctls, and single camera input selection.

## Control Flow

Format setup starts from the remote VFE subdevice. `video_get_subdev_format()` queries the connected subdev source pad, finds the matching `camss_format_info`, and converts media-bus dimensions/code into `v4l2_pix_format_mplane`. Userspace `TRY_FMT`/`S_FMT` flows through `__video_try_fmt()`, which selects a supported pixelformat, clamps dimensions, calculates aligned bytesperline and sizeimage for each plane, and applies extra preservation/clamping for line-based PIX outputs.

Queue setup reports the active format's plane sizes. Buffer initialization reads scatter-gather DMA addresses from `vb2_dma_sg_plane_desc()` and computes the second plane address for semi-planar NV formats. Queued buffers are passed to the hardware owner through `video->ops->queue_buffer()`.

Streaming first powers the media pipeline with `v4l2_pipeline_pm_get()`, starts a media pipeline object, validates that the active video format matches the remote subdev format, then walks upstream through sink pads and calls `s_stream(1)` on each subdevice. Stop walks the same upstream chain with `s_stream(0)`, stops the media pipeline, and asks the hardware owner to flush buffers as errors. Unprepare drops pipeline PM.

Registration initializes the vb2 queue with DMA-SG memory operations, creates the video media entity sink pad, initializes a default 1920x1080 format, sets V4L2 capabilities including `V4L2_CAP_IO_MC`, registers the video device, stores drvdata, and increments the CAMSS refcount.

## Dependencies

The file depends on V4L2 core, media-controller helpers, vb2 DMA-SG memory operations, and CAMSS format metadata. Actual hardware queueing and flushing are delegated through `struct camss_video_ops`, which VFE installs from `camss-vfe.c` and generation-specific code.

## Integration Points

`msm_vfe_register_entities()` creates one `camss_video` per VFE line and calls `msm_video_register()`, then links the VFE source pad to the video sink pad. During streaming, this file drives upstream VFE, CSID, CSIPHY, and sensor subdevs through media graph links. Buffer queue and flush calls integrate with gen1 or v2 VFE output logic.

## Risks

Streaming depends on a valid enabled media route from video node to sensor; missing or non-subdev links return `-EPIPE` or stop traversal early. Active video format must match remote subdev state at stream-on, so userspace can get `-EPIPE` after graph changes. DMA address setup assumes the scatterlist first entry is usable and derives NV chroma address from luma stride/height. `video_stop_streaming()` returns immediately on upstream stop error, which can skip pipeline stop and buffer flush in that failure path.

## Test/Build Signals

Build signals include successful linkage against vb2 DMA-SG, V4L2 ioctl, and media-controller APIs. Runtime signals include visible capture nodes, correct `v4l2-ctl --list-formats-ext` output, successful `REQBUFS/QBUF/STREAMON/DQBUF/STREAMOFF`, accurate plane payload sizes, no `Failed to start media pipeline` or format mismatch errors, and buffers being returned with expected states on stream stop and start failure.
