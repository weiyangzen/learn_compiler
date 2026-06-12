# Research: sources/linux/drivers/media/pci/cx18/cx18-ioctl.c

## Purpose
This file implements the cx18 V4L2 ioctl table. It handles capabilities, input/audio/tuner/frequency/standard control, video and VBI formats, sliced VBI service validation, encoder index retrieval, encoder commands, logging, debug register access, vb2 ioctls, and event subscription.

## Important APIs/Data Structures
Public helpers are `cx18_service2vbi()`, `cx18_expand_service_set()`, `cx18_get_service_set()`, `cx18_set_funcs()`, `cx18_do_s_std()`, `cx18_do_s_frequency()`, and `cx18_do_s_input()`. Static format tables describe MPEG and YUV formats. Internal helpers validate sliced VBI service lines, process `struct cx18_enc_idx_entry` into `struct v4l2_enc_idx`, and implement many `v4l2_ioctl_ops`.

## Control Flow
Format ioctls clamp dimensions, select MPEG or YUV pixel formats, update vb2 sizing, and forward decoder pad format changes. VBI ioctls sanitize raw/sliced settings and call A/V subdevice VBI ops. Input/frequency/standard setters mute, update state, call subdevices, and unmute where needed. Encoder commands start/stop/pause/resume capture through fileops and mailbox APIs. Index reads drain IDX MDLs from `q_full`, convert entries, return consumed MDLs to firmware, and reload free queues. `cx18_set_funcs()` installs the ioctl table on each video device.

## Dependencies
It depends on local IO, mailbox, I2C, queues, fileops, VBI, audio, video, streams, GPIO, controls, cards, A/V core, V4L2 events, vb2 ioctl helpers, and `tveeprom`.

## Integration Points
File handles created by fileops reach this table through registered video devices. Controls and stream state in `struct cx18` determine ioctl behavior. A/V decoder subdevice calls perform actual video/VBI hardware changes.

## Risks
Many setters reject changes during capture to avoid firmware inconsistency. `cx18_do_s_input()` appears to compare `card_input->video_type` to `V4L2_INPUT_TYPE_TUNER`, while card tables use `CX18_CARD_INPUT_VID_TUNER`; that is a suspicious integration point. IDX processing assumes aligned whole index entries.

## Test/Build Signals
Build validates V4L2 ioctl/vb2 signatures. Runtime signals include correct `VIDIOC_QUERYCAP`, input/audio enumeration, standard switching before capture, `-EBUSY` during unsafe changes, valid YUV buffer sizes, sliced VBI caps, encoder command behavior, and index entries during MPEG capture.
