# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-v4l2.c

## Purpose
This file exposes the live display/capture path as a V4L2 video-capture device. It lets users select a camera or multi-camera view, captures UYVY frames from the display SDRAM area through P2M DMA, and provides a motion-trace display control plus PAL/NTSC switching.

## Important APIs and Data Structures
The main state is stored directly in `struct solo_dev`: `vfd`, `vidq`, `vidq_active`, `cur_disp_ch`, `disp_thread_wait`, `erasing`, `frame_blank`, `sequence`, `old_write`, locks, and video size/standard fields.

`solo_video_qops`, `solo_v4l2_fops`, and `solo_v4l2_ioctl_ops` define the VB2 and V4L2 behavior. The queue uses `vb2_dma_contig_memops`.

Image layout macros derive fixed UYVY geometry: hardware line stride is `SOLO_HW_BPL`, exported bytes-per-line is `video_hsize * 2`, image height is `video_vsize * 2`, and format is always `V4L2_PIX_FMT_UYVY`.

## Control Flow
Window programming is handled by `solo_win_setup()`, `solo_v4l2_ch()`, and helpers for 4-up and 16-up extended inputs. `solo_v4l2_set_ch()` turns on display erase, disables the previous display selection, enables the new one, and records `cur_disp_ch`.

When streaming starts, `solo_start_thread()` creates the display thread and enables `SOLO_IRQ_VIDEO_IN`. The ISR wakes `disp_thread_wait`. The thread periodically calls `solo_thread_try()`, compares the current hardware write page against `old_write`, removes a queued VB2 buffer, and calls `solo_fillbuf()`.

`solo_fillbuf()` either fills a blank UYVY frame while erase is active or P2M-copies from `SOLO_DISP_EXT_ADDR + old_write * SOLO_HW_BPL * vlines` into the contiguous VB2 buffer. It then sets payload, sequence, timestamp, and completion state.

PAL/NTSC switching goes through `solo_set_video_type()`, which refuses changes while the display or any encoder queue is busy, reinitializes display, encoder, and Techwell hardware, updates encoder modes, and restores the current display channel.

## Dependencies
The file depends on V4L2 core/ioctl/event/control APIs, videobuf2 DMA-contig, kthreads, P2M DMA, Techwell video status, display/encoder/Techwell init hooks, and SOLO register definitions.

## Integration Points
This is the primary display node created by `solo_v4l2_init()`. Encoder nodes share standard switching through `solo_set_video_type()`. Input enumeration calls `tw28_get_video_status()` for physical camera inputs. Motion-trace control writes motion overlay registers that relate to motion-detection data configured elsewhere.

## Risks
The erase sequence busy-waits in some input-switch and init paths by repeatedly calling `erase_off()` without sleeping. Capture depends on `old_write` tracking hardware page changes; missed or repeated pages can duplicate/drop frames. `solo_set_video_type()` reinitializes several subsystems and assumes all encoder pointers are valid. Extended input indexing encodes 4-up and 16-up layouts, so channel-count changes must preserve bounds.

## Test and Build Signals
Runtime signals include a display `/dev/videoN` device, correct input enumeration for physical and extended inputs, working UYVY capture through read and streaming I/O, blank frames during erase transitions, correct PAL/NTSC geometry, and no busy-change acceptance while VB2 queues are active. Build requires V4L2 and VB2 DMA-contig support.
