# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/common.h

## Purpose
This header declares shared Exynos4 camera helper APIs implemented in `common.c`.

## Important APIs/data structures
It declares `fimc_find_remote_sensor(struct media_entity *entity)` and `__fimc_vidioc_querycap(struct device *dev, struct v4l2_capability *cap)`. The declarations expose media-controller, V4L2 subdev, device, and V4L2 capability types.

## Control flow
There is no executable control flow. The header enables call sites to resolve the shared graph-discovery and capability helper functions.

## Dependencies
It includes Linux device and videodev2 definitions plus media entity and V4L2 subdev declarations.

## Integration points
`fimc-capture.c` includes this header to discover remote sensors and implement its querycap ioctl. Any other Exynos4 camera file that needs common helper behavior should include this header rather than open-coding the prototypes.

## Risks
The header exposes only prototypes, so ABI/API drift risk is low. Callers still need to satisfy the locking assumptions documented in `common.c`: graph traversal should occur under the media graph mutex or while streaming.

## Test/build signals
Compile signals are successful type resolution and no conflicting prototypes. Runtime behavior is covered through tests of the `common.c` users.
