# Research: sources/linux/drivers/media/usb/pwc/pwc-v4l.c

## Purpose
This file implements the PWC driver's V4L2 ioctl operations and V4L2 control handling.

## Important APIs/data structures
Important public symbols are `pwc_init_controls(struct pwc_device *)` and `const struct v4l2_ioctl_ops pwc_ioctl_ops`. Local control definitions include standard V4L2 controls plus custom controls created with `PWC_CID_CUSTOM()`, such as auto contour, contour, noise reduction, AWB speed/delay, and save/restore buttons.

## Control flow
`pwc_init_controls()` reads default values from the camera, creates V4L2 controls, clusters auto/manual controls, and conditionally adds pan/tilt controls. Ioctl helpers validate and set formats, enumerate formats/sizes/intervals, report input and capability data, and update stream parameters. Control callbacks read volatile gain/AWB/exposure values with short cache windows and write hardware settings through USB control helpers.

## Dependencies
The file depends on V4L2 control and ioctl APIs, `pwc.h`, jiffies/time helpers, vb2 busy checks, and control/mode helper functions from `pwc-ctrl.c`.

## Integration points
`pwc-if.c` installs `pwc_ioctl_ops` in the video device template and calls `pwc_init_controls()` during probe. Format and frame-interval ioctls call `pwc_set_video_mode()` and `pwc_get_fps()` from `pwc-ctrl.c`. vb2 ioctls are delegated to standard vb2 helpers.

## Risks
Control semantics differ by codec family: codec2 has separate autogain/exposure controls, while codec3 clusters gain and exposure under autogain. `pwc_s_fmt_vid_cap()` and `pwc_s_parm()` reject changes while the queue is busy, so callers must stop streaming first. Hardware read failures fall back to default values during control initialization, which may hide camera-specific issues.

## Test/build signals
Build signals include successful registration of V4L2 controls and ioctl ops. Runtime signals include `VIDIOC_QUERYCAP`, format enumeration for raw and YUV420, size/interval enumeration, successful control get/set events, proper busy rejection during active streaming, and correct pan/tilt controls only on motor-capable devices.
