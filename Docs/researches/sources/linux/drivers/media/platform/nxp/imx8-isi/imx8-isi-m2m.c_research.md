# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-m2m.c

## Purpose

This file implements the i.MX8 ISI V4L2 memory-to-memory video node. It exposes an M2M device that reads source frames from memory, programs an ISI pipe for scaling, conversion, alpha, and flipping, writes destination frames back to memory, and integrates that processing path into the existing ISI media graph.

## Important APIs/Data Structures

- `struct mxc_isi_m2m_buffer` extends `v4l2_m2m_buffer` with per-plane DMA addresses.
- `struct mxc_isi_m2m_ctx_queue_data` stores each queue's `v4l2_pix_format_mplane`, selected `mxc_isi_format_info`, and sequence counter.
- `struct mxc_isi_m2m_ctx` owns one file handle, two queue states, vb2 serialization, per-context controls, and a `chained` resource flag.
- `mxc_isi_m2m_ops`, `mxc_isi_m2m_vb2_qops`, `mxc_isi_m2m_ioctl_ops`, and `mxc_isi_m2m_fops` are the V4L2 M2M, vb2, ioctl, and file-operation entry tables.
- Controls are `V4L2_CID_ALPHA_COMPONENT`, `V4L2_CID_HFLIP`, and `V4L2_CID_VFLIP`.

## Control Flow

- `mxc_isi_m2m_register()` initializes the shared M2M object, registers a `video_device`, creates a source media entity named `mxc_isi.output`, links it to the crossbar, and creates media interface links to both the M2M source and the pipe capture video node.
- `mxc_isi_m2m_open()` allocates a per-file context, initializes the V4L2 file handle, creates source and destination vb2 queues through `v4l2_m2m_ctx_init()`, sets default formats, and installs controls.
- Format ioctls enumerate supported ISI formats, clamp output/capture formats through `mxc_isi_format_try()`, and propagate output format settings to the capture queue.
- `mxc_isi_m2m_vb2_prepare_streaming()` resumes runtime PM, acquires the shared pipe on the first user, optionally chains the channel for wide source frames, and increments usage counters.
- `mxc_isi_m2m_device_run()` disables the channel, reconfigures it when the active context changes, applies controls, programs source and destination DMA addresses, enables the channel, and starts M2M memory read.
- `mxc_isi_m2m_frame_write_done()` runs from the pipe IRQ callback, removes current source/destination buffers, copies metadata, updates sequences, completes both buffers, and finishes the M2M job.
- Stop/unprepare paths return queued buffers as errors, release chained resources, disable/release the pipe on the last user, and drop runtime PM.

## Dependencies

- Depends on V4L2 M2M, vb2 DMA-contig, media controller entities/links, V4L2 controls/events, runtime PM, and mutex/spinlock primitives.
- Uses ISI helpers declared through `imx8-isi-core.h`, including channel acquire/release/configuration, format helpers, DMA buffer helpers, and pipe resources.
- Shares format and vb2 helper code with `imx8-isi-video.c` and register programming with the pipe/channel layer.

## Integration Points

- Registers a `/dev/video*` M2M node with `V4L2_CAP_VIDEO_M2M_MPLANE`.
- Uses pipe 0 as its processing channel and connects its media entity into the ISI crossbar input side.
- Reuses capture video format helpers so the M2M and capture nodes agree on pixel layout, plane sizes, and DMA address derivation.
- Runtime PM ties M2M streaming lifetime to the parent ISI device.

## Risks

- The shared `m2m->usage_count`, `chained_count`, and `last_ctx` state must remain balanced across prepare/unprepare, suspend/resume, and error exits.
- The listed source contains duplicated declarations around `mxc_isi_m2m_vb2_prepare_streaming()` and `mxc_isi_m2m_try_fmt_vid()`, which is a direct compile risk if present in the built tree.
- Context switching relies on `m2m->last_ctx`; stale state would program frames with the wrong format or scaling.
- Chaining is based on source width, so width limit and unchain logic must match the pipe/channel resource model.

## Test/Build Signals

- Build should compile this file into the ISI driver without duplicate-definition or duplicate-declaration errors.
- Runtime smoke signals are successful `VIDIOC_QUERYCAP`, format enumeration, `REQBUFS/QBUF/STREAMON`, and paired source/destination buffer completion.
- Exercise same-size bypass, scaled output, RGB/YUV conversion, alpha, horizontal/vertical flip, and wide-frame chaining.
- Suspend/resume while an M2M context is streaming should restore channel ownership and force reconfiguration by clearing `last_ctx`.
