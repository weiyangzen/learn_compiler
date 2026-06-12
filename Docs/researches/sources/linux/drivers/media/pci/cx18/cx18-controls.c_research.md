# Research: sources/linux/drivers/media/pci/cx18/cx18-controls.c

## Purpose
This file provides cx18-specific callbacks for the shared `cx2341x_handler` MPEG encoder control layer. It adapts V4L2 MPEG/audio/video controls to decoder formatting, audio clock updates, stereo mode tracking, and sliced VBI insertion setup.

## Important APIs/Data Structures
`cx18_cxhdl_ops` is the exported `struct cx2341x_handler_ops`. Local callbacks include `cx18_s_stream_vbi_fmt()`, `cx18_s_video_encoding()`, `cx18_s_audio_sampling_freq()`, and `cx18_s_audio_mode()`. The implementation updates `struct cx18` fields such as `vbi.insert_mpeg`, `dualwatch_stereo_mode`, and the `cxhdl` dimensions.

## Control Flow
When a control changes, the cx2341x handler invokes these callbacks. VBI format changes reject busy analog capture, allocate a ring of sliced MPEG insertion buffers on first enable, choose defaults if no service lines are selected, and enable or disable private stream insertion. Video encoding changes update the A/V decoder pad format, halving width for MPEG-1. Audio sample-rate changes broadcast clock frequency to audio subdevices. Audio mode changes cache the selected dualwatch mode.

## Dependencies
It depends on `cx18-driver.h`, card/ioctl/audio/mailbox headers, V4L2 controls, `cx2341x_handler`, and subdevice calls to the A/V decoder.

## Integration Points
`cx18_init_struct1()` installs `cx18_cxhdl_ops` into `cx->cxhdl`. File read paths later consume `vbi.insert_mpeg` and allocated sliced MPEG buffers to splice VBI packets into MPEG program streams.

## Risks
VBI insertion is valid only for IVTV-style VBI in MPEG-2 PS/DVD/SVCD streams. Enabling it for incompatible stream types is intentionally downgraded to none. Allocation failure must unwind all per-frame buffers. Control changes during capture are blocked where they would not affect running firmware safely.

## Test/Build Signals
Build validates the handler ops signature. Runtime signals include successful control changes before capture, `-EBUSY` during active analog capture for VBI format changes, correct audio sample clock behavior, and MPEG PS reads containing inserted sliced VBI when enabled.
