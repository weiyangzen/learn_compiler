# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vidc.c

## Purpose
This file is the generic V4L2 mem2mem front end for Iris. It implements open/close, V4L2 file operations, ioctl dispatch, vb2 queue setup, mem2mem ops, session list management, capability queries, frame-size/interval reporting, selection handling, event subscription, and decoder/encoder command routing.

## Important APIs/data structures
Public functions are `iris_open()`, `iris_close()`, and `iris_init_ops()`. Static operation tables include `iris_v4l2_file_ops`, `iris_vb2_ops`, `iris_v4l2_ioctl_ops_dec`, `iris_v4l2_ioctl_ops_enc`, and `iris_m2m_ops`. Session helpers add/remove instances from `core->instances`.

## Control flow
Open determines decoder versus encoder from video-device name, runtime-resumes and initializes the core, allocates a platform instance, initializes V4L2 file handle and mem2mem context, runs codec-specific init, and adds the session. Close frees controls/m2m context, closes firmware session, transitions to deinit, destroys internal buffers, checks leaks, removes the session, and frees formats/instance.

## Dependencies
It depends on V4L2 ioctl/event/mem2mem, vb2 DMA-contig, runtime PM, Iris instance/state, decoder, encoder, vb2, VPU buffer, and platform common definitions.

## Integration points
`iris_probe.c` installs these ops into video devices. Codec files implement domain-specific behavior. HFI ops close sessions and stream commands. Vb2 callbacks drive firmware queueing.

## Risks
`iris_add_session()` does not return an error when max sessions is exceeded; unsupported sessions fail later in queue setup. Close checks internal buffer leaks only after attempting destruction. Empty `device_run()` indicates actual work submission is driven by qbuf/HFI rather than mem2mem scheduler execution.

## Test/build signals
Runtime tests should cover open/close loops, max-session behavior, decoder and encoder ioctl tables, frame-size/interval ioctls, selection ioctls, event subscription, command gating, and internal-buffer leak logs on close.
