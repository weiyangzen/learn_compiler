# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-csi.h

## Purpose
This header declares the RKISP1 internal CSI-2 receiver interface used by the platform driver and async sensor binding code.

## Important APIs/data structures
It forward-declares `struct rkisp1_csi`, `struct rkisp1_device`, and `struct rkisp1_sensor_async`. It declares initialization/cleanup, subdevice register/unregister, and `rkisp1_csi_link_sensor()` for creating the sensor-to-CSI media link.

## Control flow
No executable flow is present. The declared lifecycle is: initialize PHY resources during platform probe, register the CSI subdevice with media/V4L2 entities, link async-bound sensors to it, unregister entities during teardown, and clean up PHY resources after unregister.

## Dependencies
The header relies on including translation units to provide V4L2 subdev type declarations before use; in the listed code, `rkisp1-dev.c` includes V4L2 headers before this header and `rkisp1-csi.c` includes `rkisp1-common.h` first.

## Integration points
`rkisp1-dev.c` calls all declared functions. `rkisp1-csi.c` implements them.

## Risks
Because this header uses `struct v4l2_subdev *` without including the V4L2 subdev header directly, include order matters. A standalone include in a new C file could fail unless another header provides the declaration first.

## Test/build signals
Compilation of `rkisp1-dev.o` and `rkisp1-csi.o` confirms include order and prototypes. Runtime probe on a CSI-capable SoC exercises the full declared lifecycle.
