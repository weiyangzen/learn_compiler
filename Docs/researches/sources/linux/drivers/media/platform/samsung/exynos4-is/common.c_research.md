# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/common.c

## Purpose
This file provides shared helper functions for the Samsung S5P/Exynos4 camera subsystem. It abstracts media-graph traversal to find the remote sensor and fills common V4L2 capability strings.

## Important APIs/data structures
The exported APIs are `fimc_find_remote_sensor()` and `__fimc_vidioc_querycap()`. They operate on `struct media_entity`, `struct media_pad`, `struct v4l2_subdev`, `struct device`, and `struct v4l2_capability`. Sensor matching depends on subdev group IDs `GRP_ID_FIMC_IS_SENSOR` and `GRP_ID_SENSOR`.

## Control flow
`fimc_find_remote_sensor()` starts at entity pad 0 and walks upstream while the current pad is a sink. It follows the first remote source pad, verifies the remote entity is a V4L2 subdev, returns the subdev when its group ID identifies a sensor, and otherwise moves to that subdev's first pad. `__fimc_vidioc_querycap()` copies the device driver's name into both the V4L2 driver and card fields.

## Dependencies
The file depends on media controller entity helpers, V4L2 subdev helpers, and `media/drv-intf/exynos-fimc.h` group IDs. It is built as the common helper object selected by multiple Exynos4 camera drivers.

## Integration points
`fimc-capture.c` uses `fimc_find_remote_sensor()` during media link setup and `__fimc_vidioc_querycap()` in its video-node querycap ioctl. Other Exynos4 camera components can link against the exported symbols.

## Risks
The graph walk assumes a simple upstream chain through pad 0 for non-sensor subdevs and uses `media_pad_remote_pad_first()`, so complex graphs or multiple enabled links may not be fully represented. Querycap reports only the kernel driver name, not a more specific card model.

## Test/build signals
Build signals include exported symbol resolution for users of the common helper module. Runtime signals include correct sensor discovery during FIMC link setup and expected `VIDIOC_QUERYCAP` strings on Exynos4 camera video nodes.
