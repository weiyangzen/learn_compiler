# Research: sources/linux/drivers/media/pci/saa7134/saa7134-video.c

## Purpose

This file implements the V4L2 video and radio frontend for Philips/NXP saa7134 analog TV cards. It owns video standard tables, pixel format tables, decoder/scaler programming, VB2 capture queue operations, V4L2 ioctl handlers, control handling, video/radio device templates, video-port setup, and video IRQ completion. It translates userspace capture choices into saa7134 register programming and coordinates with tuner, audio, VBI, MPEG, and media-controller integration.

## Important APIs and data structures

- Module parameters: `video_debug`, `gbuffers`, `noninterlaced`, `gbufsize`, and `secam` tune debug output, buffer defaults, field handling, and SECAM variant selection.
- `formats[]` maps supported V4L2 fourcc formats to hardware pixel mode bits, depth, planar layout, byte/word swap, and chroma plane ordering.
- `tvnorms[]` maps V4L2 analog standards to decoder/scaler register values and active/VBI geometry.
- `vb2_qops` provides capture queue callbacks: `queue_setup`, `buffer_init`, `buffer_prepare`, `saa7134_vb2_buffer_queue`, `saa7134_vb2_start_streaming`, and `saa7134_vb2_stop_streaming`.
- `video_ioctl_ops` and `radio_ioctl_ops` expose capture, VBI, tuner, input, standard, crop/selection, frequency, event, and optional debug-register ioctls.
- Exported entry points include `saa7134_querycap`, input/std/tuner/frequency helpers, `saa7134_video_init1`, `saa7134_video_init2`, `saa7134_video_fini`, `saa7134_videoport_init`, and video IRQ handlers.

## Control flow

Initialization starts in `saa7134_video_init1()`: it validates buffer module parameters, creates V4L2 controls, initializes video and VBI DMA queues, chooses a default BGR24 720x576 interlaced format, optionally configures a video output port, and initializes VB2 queues with scatter-gather DMA memory operations. `saa7134_video_init2()` then programs the default PAL-like norm, selects input 0, applies controls, and initializes audio mute/volume.

Format negotiation flows through `saa7134_try_fmt_vid_cap()` and `saa7134_s_fmt_vid_cap()`. The driver checks the fourcc against `formats[]`, clamps size against crop bounds/current crop, resolves field mode, aligns width to four pixels, and stores the chosen format in `dev->fmt`, `dev->width`, `dev->height`, and `dev->field`.

Streaming uses VB2. `queue_setup()` validates dimensions, sizes buffers, and enables the analog tuner media link if needed. `buffer_prepare()` validates page alignment, computes image size, sets the payload, and builds the saa7134 page table from the SG list. `buffer_activate()` writes scaler registers through `set_size()`, sets the output format and DMA channel registers, handles packed versus planar YUV planes, starts DMA via `saa7134_set_dmabits()`, and arms the timeout. `saa7134_irq_video_done()` waits for the expected top/bottom field sequence before finishing the current buffer and advancing the queue.

Input and standard changes go through `video_mux()` and `set_tvnorm()`. They update device state, program decoder registers through `saa7134_set_decoder()`, notify V4L2 subdevices with `saa_call_all()`, and trigger audio input/scanning changes.

## Dependencies

This file depends on `saa7134.h` for device state, board metadata, register helpers, queue helpers, and exported prototypes, and on `saa7134-reg.h` for register offsets and bit definitions. It uses the V4L2 core, VB2 DMA-SG, V4L2 controls/events, tuner subdevice calls, optional media-controller APIs, and optional advanced debug support.

## Integration points

- V4L2 userspace enters through `video_fops`, `radio_fops`, and their ioctl tables.
- Shared saa7134 core queue helpers handle page table allocation, buffer queuing, timeout, finish, and DMA bit programming.
- Audio integration goes through `saa7134_tvaudio_setinput()`, `setmute()`, `setvolume()`, `do_scan()`, and `close()`.
- Tuner and decoder subdevices are notified via `saa_call_all()` and `saa_call_empress()`.
- MPEG/DVB paths integrate through `dev->mops`, Empress queue conflicts, and the video signal-change callback.
- Media-controller builds can adjust links to keep analog capture from conflicting with DVB routing.

## Risks

- DMA requires page-aligned buffers; enabling `saa7134_userptr` is explicitly risky because arbitrary user pointers may violate hardware alignment.
- Planar video capture conflicts with Empress/TS use of DMA resources and can return `-EBUSY`.
- Register programming is tightly coupled to analog standards, crop geometry, and board input mux values; incorrect board metadata can produce invalid capture or audio routing.
- Signal-loss handling changes sync and automute state asynchronously from IRQ context.
- SECAM override is string-based and affects norm selection globally.

## Test/build signals

Build coverage requires the saa7134 driver and V4L2/VB2 dependencies to compile with optional `CONFIG_MEDIA_CONTROLLER`, `CONFIG_VIDEO_ADV_DEBUG`, and MPEG/DVB settings. Runtime smoke signals include successful `/dev/video*` and `/dev/radio*` registration, `VIDIOC_QUERYCAP`, format enumeration, `REQBUFS`/`STREAMON`/`DQBUF`, tuner frequency changes, crop selection, standard switching, and IRQ-driven frame completion without buffer timeouts.
