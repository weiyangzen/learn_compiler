# Research: sources/linux/drivers/media/usb/usbtv/usbtv-video.c

## Purpose
This file implements the V4L2 capture side of the USBTV007 driver. It programs decoder registers for TV standard and input selection, exposes a YUYV capture device, manages videobuf2 buffers, converts device-specific 256-byte image chunks into interlaced frames, and controls the isochronous USB video stream.

## Important APIs/data structures
`norm_params` maps supported 525/625-line standards to 720x480 or 720x576 capture dimensions. The V4L2 surface is `usbtv_ioctl_ops`, `usbtv_fops`, and V4L2 controls handled by `usbtv_s_ctrl()`. The vb2 integration is `usbtv_vb2_ops` and `struct usbtv_buf`. USB stream state lives in `struct usbtv` fields such as `n_chunks`, `frame_id`, `chunks_done`, `last_odd`, `sequence`, `isoc_urbs`, and `bufs`.

## Control flow
Initialization in `usbtv_video_init()` sets an NTSC-sized default norm, initializes locks and the buffer list, creates a vmalloc vb2 queue, registers standard image controls, registers the V4L2 device, and registers a video node. When streaming starts, `usbtv_start_streaming()` resets field/sequence state and calls `usbtv_start()`. `usbtv_start()` pauses audio, selects USB alternate setting 0, writes capture/norm/input/control setup, switches to alternate setting 1, resumes audio, allocates 16 isochronous URBs, and submits them. `usbtv_iso_cb()` walks completed packets, splits them into 256-byte chunks, and passes them to `usbtv_image_chunk()`. Valid chunks are copied into the first queued vb2 buffer by `usbtv_chunk_to_vbuf()`, using field and chunk numbers to reconstruct interlaced YUYV scan lines. At frame completion, the buffer is timestamped, sequenced, given full payload, completed, and removed from the queue. Stop kills/free URBs and returns queued buffers with error.

## Dependencies
This file depends on V4L2 device/ioctl/control APIs, videobuf2 vmalloc queues, Linux USB isochronous URBs, spinlocks/mutexes, and shared USBTV constants and state from `usbtv.h`. Register programming uses `usbtv_set_regs()` from `usbtv-core.c`; audio coordination uses `usbtv_audio_suspend()` and `usbtv_audio_resume()`.

## Integration points
USB probe calls `usbtv_video_init()` and disconnect calls `usbtv_video_free()`. Userspace sees a `VFL_TYPE_VIDEO` capture node with read, mmap, poll, and streaming ioctls. The input/std ioctls reprogram hardware registers directly, while control ioctls write brightness, contrast, saturation, hue, and sharpness registers.

## Risks
Device programming consists of reverse-engineered register tables, so small changes can affect hardware behavior broadly. The chunk reconstruction path depends on exact header decoding, chunk counts, and interlaced odd/even ordering; malformed or dropped chunks produce error buffers. `usbtv_select_norm()` has a duplicated `ret = -EINVAL` line under the final norm-selection `else`, which is harmless but visually suspicious. Streaming startup temporarily kills audio URBs while changing alternate settings, so failures between suspend and resume can leave audio paused until later recovery. The control handler performs read-modify-write for brightness/contrast using a small heap buffer and must handle USB failures cleanly.

## Test/build signals
Build signals include successful compilation with V4L2, vb2 vmalloc, and USB enabled. Runtime signals include video node registration, successful `VIDIOC_QUERYCAP`, enum format reporting YUYV, standard/input selection, buffer allocation with at least two buffers, successful stream on/off, monotonically increasing sequence numbers, expected 720x480 or 720x576 frame sizes, and absence of repeated ISO resubmit warnings.
