# Research: sources/linux/drivers/media/usb/gspca/gspca.c

## Purpose
This file is the main gspca USB camera core. It provides V4L2 device registration, videobuf2 queue management, USB URB allocation and teardown, packet dispatch to subdrivers, frame assembly, input-button support, stream start/stop, format enumeration, and suspend/resume plumbing.

## Important APIs/Data Structures
The core implements exported APIs declared in `gspca.h`: `gspca_dev_probe()`, `gspca_dev_probe2()`, `gspca_disconnect()`, `gspca_frame_add()`, and PM helpers. Internal key structures include `ep_tb_s` for alternate-setting bandwidth selection, `gspca_qops` for vb2 queue callbacks, `dev_fops` and `dev_ioctl_ops` for V4L2 operations, and `gspca_template` for video device registration.

## Control Flow
Probe allocates the private device, registers `v4l2_device`, initializes vb2 queue state, calls subdriver `config`, `init`, and `init_controls`, selects a default mode, registers input if needed, and registers the video node. Streaming starts through vb2 `start_streaming`, which calls `gspca_init_transfer()`: it runs optional subdriver `isoc_init`, selects bulk or ISOC endpoint/alt setting, creates URBs unless suppressed, calls subdriver `start`, submits URBs, and handles bandwidth fallback. URB completions call `fill_frame()` or `bulk_irq()`, which dispatch to subdriver `pkt_scan()`. Subdrivers complete buffers via `gspca_frame_add()`.

## Dependencies
The file depends on Linux USB, V4L2 ioctl/control/event/fh APIs, videobuf2 vmalloc memory operations, optional input support, PM support, and subdriver `sd_desc` contracts. It uses kernel synchronization primitives including mutexes, spinlocks, wait queues, and vb2 queue locks.

## Integration Points
All listed gspca subdrivers enter through `gspca_dev_probe()` or `gspca_dev_probe2()` and rely on this core for V4L2/vb2/USB lifecycle. V4L2 userspace enters through `video_ioctl2`, vb2 file ops, and ioctl callbacks implemented here. Optional subdriver hooks add JPEG compression, stream parameters, debug registers, input events, stop phases, and dequeue callbacks.

## Risks
Frame assembly depends on correct subdriver packet sequencing; bad `FIRST`/`LAST` ordering can drop or overflow buffers. URB and input teardown must avoid races with completion handlers. Bandwidth selection is heuristic and can choose lower alternate settings on `-ENOSPC`. `gspca_dev_probe()` rejects multi-config devices and nonzero video interfaces in multi-interface devices, which subdrivers must account for.

## Test/Build Signals
Build signals include successful export use by subdrivers and no missing optional-API guards. Runtime signals include video node registration, correct format/frame-size enumeration, streamon/streamoff without leaked URBs, vb2 buffer completion with timestamps, disconnect while streaming, suspend/resume while idle and active, and input event delivery for devices with camera buttons.
