# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-v4l2-enc.c

## Purpose
This file exposes one encoded-video V4L2 capture device per SOLO6x10 channel. It supports MPEG4 on SOLO6010, H.264 on SOLO6110, and MJPEG on both, manages encoder bandwidth and hardware register programming, copies encoded frames from the hardware ring through P2M DMA, and exposes controls for image settings, GOP/QP, motion detection, and OSD text.

## Important APIs and Data Structures
`struct solo_enc_dev` in `solo6x10.h` is the main per-channel state: V4L2 controls/device/queue, channel number, mode, GOP, QP, interval, dimensions, OSD/JPEG/VOP headers, active VB2 buffer list, descriptor DMA memory, and locks.

`struct solo_enc_buf` is a transient ring-processing object containing encoder type, VOP header pointer, and a motion flag. `vop_header` is a 16-word little-endian hardware status/header block with helpers for type, offsets, and sizes.

The V4L2 operations are collected in `solo_enc_fops`, `solo_enc_ioctl_ops`, and `solo_enc_video_qops`. Controls include standard picture controls, `V4L2_CID_MPEG_VIDEO_GOP_SIZE`, `V4L2_CID_MPEG_VIDEO_H264_MIN_QP`, motion-detection controls, and custom `V4L2_CID_OSD_TEXT`.

## Control Flow
`solo_enc_v4l2_init()` allocates a coherent VOP-header buffer, creates one encoder node per channel with `solo_enc_alloc()`, initializes remaining bandwidth, and starts the shared ring thread. `solo_enc_alloc()` builds controls, initializes the VB2 SG queue, prepares codec headers, allocates coherent P2M descriptors, allocates/registers the `video_device`, and stores defaults.

Streaming starts at `solo_enc_start_streaming()`, which calls `solo_enc_on()`. That updates mode/header state, checks and subtracts bandwidth, programs encoder registers for standard and extended streams, and enables capture scaling. Stop reverses bandwidth accounting, disables the channel, and completes queued buffers with errors.

`solo_enc_v4l2_isr()` only wakes the ring thread. `solo_ring_thread()` calls `solo_handle_ring()`, which consumes hardware queue entries from `SOLO_VE_MPEG4_QUE()`, reads the VOP header with `enc_get_mpeg_dma()`, validates offsets, checks motion state, and dispatches to the relevant channel. `solo_enc_handle_one()` removes one queued VB2 buffer and `solo_enc_fillbuf()` fills it as MPEG/H.264 or MJPEG.

Frame payload transfer uses `solo_send_desc()` to translate a VB2 scatter-gather table into P2M descriptors, handling ring wrap with separate DMA calls when needed. `solo_enc_buf_finish()` copies the software VOP/SPS-style header for keyframes or the prepared JPEG header for MJPEG before userspace sees the completed buffer.

## Dependencies
The file depends on V4L2, VB2 DMA-SG memory operations, kthreads/freezer, P2M DMA, Techwell controls/status, JPEG header tables, motion/OSD helpers declared in `solo6x10.h`, and encoder/capture register macros.

## Integration Points
`solo_set_video_type()` calls `solo_update_mode()` for each encoder after PAL/NTSC changes. Techwell controls are forwarded through `tw28_set_ctrl_val()`. Motion detection uses shared motion registers and queues `V4L2_EVENT_MOTION_DET`. OSD text calls `solo_osd_print()`. The shared P2M subsystem moves payloads from SDRAM to userspace buffers.

## Risks
Bandwidth accounting must stay balanced; failed starts after subtracting bandwidth or duplicate stops would affect other encoders. `FRAME_BUF_SIZE` is a fixed 400 KiB cap, so oversized encoded frames fail with `-EIO`. Ring-header validation only checks the MPEG offset; malformed sizes can still cause frame errors. `solo_send_desc()` contains a hardware workaround for wrapped descriptors, so descriptor batching changes can reintroduce timeout behavior. Motion state is split across per-channel and device masks, requiring correct lock use.

## Test and Build Signals
Build requires V4L2, videobuf2 DMA-SG, media subdevice headers, and SOLO core code. Runtime validation includes `/dev/video*` encoder nodes per channel, correct format enumeration by chip type, working MMAP/USERPTR/READ capture, keyframe flags and codec headers, MJPEG decode success, motion events when enabled, OSD updates, and no P2M timeouts under multi-channel capture.
