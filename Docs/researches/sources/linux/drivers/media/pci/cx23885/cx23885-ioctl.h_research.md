# Research: sources/linux/drivers/media/pci/cx23885/cx23885-ioctl.h

## Purpose

This header declares the optional V4L2 advanced-debug ioctl helpers used by the cx23885 video ioctl table.

## Important APIs/Data Structures

- `cx23885_g_chip_info()` declares chip identity reporting.
- Under `CONFIG_VIDEO_ADV_DEBUG`, `cx23885_g_register()` and `cx23885_s_register()` declare register read/write helpers.
- The declarations use V4L2 debug structures and file-handle callback signatures expected by `struct v4l2_ioctl_ops`.

## Control Flow

- The header has no runtime control flow. It gates register read/write declarations with the same Kconfig symbol used by the video ioctl table.

## Dependencies

- Requires V4L2 debug struct definitions and `struct file` from including context.
- Paired with `cx23885-ioctl.c`.

## Integration Points

- Included by `cx23885-video.c`, which assigns these functions to `video_ioctl_ops` under `CONFIG_VIDEO_ADV_DEBUG`.

## Risks

- `cx23885_g_chip_info()` is declared outside the guard while its implementation is inside the guard in the C file; call sites must remain consistently guarded to avoid link issues.
- Any signature change must match V4L2 ioctl callback expectations.

## Test/Build Signals

- Build signal: configurations with and without `CONFIG_VIDEO_ADV_DEBUG` should both compile the video file without missing prototypes or unresolved symbols.
