# Research: sources/linux/tools/testing/selftests/media_tests/video_device_test.c

## Purpose
This utility exercises a V4L2 video device while the device or driver is removed. It verifies priority get/set behavior once, then loops through capability and tuner ioctls to expose lifetime regressions.

## Important APIs/Data Structures
It uses `enum v4l2_priority`, `struct v4l2_capability`, `struct v4l2_tuner`, and ioctls `VIDIOC_G_PRIORITY`, `VIDIOC_S_PRIORITY`, `VIDIOC_QUERYCAP`, and `VIDIOC_G_TUNER`. `PRIORITY_MAX` is defined as 4 for priority cycling.

## Control Flow
`main()` parses `-d /dev/videoX`, opens the device, runs `priority_test()` to change and restore priority, prints pass/fail, then calls `loop_test()`. The loop picks a random iteration count and every 10 seconds queries capabilities and tuner info, printing errors or fields.

## Dependencies
It depends on `<linux/videodev2.h>`, a V4L2 device node, and external driver/device removal for race coverage. Unlike media device tests, it does not enforce root itself.

## Integration Points
The binary is built by the media tests Makefile and fits the same manual regression model: keep ioctls active while unbind/disconnect operations happen and inspect dmesg.

## Risks
Some video devices may not support tuner ioctls, yielding benign repeated errors. Random iteration count makes duration unpredictable. The program has no automated kernel-log checking.

## Test/Build Signals
Build creates `video_device_test`. Runtime priority pass indicates basic priority API function; ongoing ioctl errors are not necessarily test failures unless accompanied by kernel warnings, Oopses, or UAF reports.
