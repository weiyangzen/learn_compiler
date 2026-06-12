# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-meta-out.h

## Purpose
`vivid-meta-out.h` defines the vivid-specific metadata output buffer and declares output metadata queue/ioctl/process functions.

## Important APIs/Data Structures
The header defines `struct vivid_meta_out_buf` with `u16 brightness`, `u16 contrast`, `u16 saturation`, and `s16 hue`. It declares `vivid_meta_out_process()`, enum/get/set format prototypes, and `extern const struct vb2_ops vivid_meta_out_qops`.

## Control Flow
V4L2 ioctl dispatch can use the format prototypes, while vb2 queue setup uses `vivid_meta_out_qops`. The output timing thread passes completed metadata buffers to `vivid_meta_out_process()`.

## Dependencies
It assumes `struct vivid_dev`, `struct vivid_buffer`, V4L2, and vb2 types are visible from including files.

## Integration Points
Included by `vivid-meta-out.c` and `vivid-kthread-out.c`.

## Risks
The declared `vidioc_s_fmt_meta_out()` is not implemented in the listed `.c` file. If an ioctl table references it directly, link failure would result; if not referenced, the stale prototype can still mislead maintainers.

## Test/Build Signals
Build checks should confirm any setter prototype has a matching implementation or is unused. Runtime signals are metadata output buffer layout and control updates.
