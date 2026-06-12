# Research: sources/linux/include/uapi/linux/v4l2-common.h

## Purpose
`v4l2-common.h` defines shared V4L2 and V4L2 sub-device UAPI constants that are common to video-node and subdev users. Its main surface is the selection API target/flag namespace and EDID transfer structure.

## Important APIs/Data Structures
Selection targets include crop targets (`V4L2_SEL_TGT_CROP`, `CROP_DEFAULT`, `CROP_BOUNDS`, `NATIVE_SIZE`) and compose targets (`V4L2_SEL_TGT_COMPOSE`, `COMPOSE_DEFAULT`, `COMPOSE_BOUNDS`, `COMPOSE_PADDED`). Selection flags are `V4L2_SEL_FLAG_GE`, `V4L2_SEL_FLAG_LE`, and `V4L2_SEL_FLAG_KEEP_CONFIG`. `struct v4l2_edid` carries a pad number, starting EDID block, block count, reserved words, and an `edid` pointer. Non-kernel compatibility aliases map older subdev names to the shared constants.

## Control Flow
There is no executable control flow. Selection behavior is expressed through target and flag values passed to ioctl structures in other V4L2 headers. Drivers interpret flags as constraints during get/set selection operations.

## Dependencies
The file includes `<linux/types.h>`. It is intended to be included through `videodev2.h` or `v4l2-subdev.h`, so its practical dependencies include those higher-level V4L2 APIs even though they are not included here.

## Integration Points
The constants are consumed by V4L2 video nodes and sub-device selection ioctls. `struct v4l2_edid` is reused by subdev EDID ioctls and video-device EDID handling.

## Risks
The risks are namespace stability and pointer handling. Selection target numeric values must remain stable because userspace passes them directly. `struct v4l2_edid` has reserved fields that callers must zero, and the `edid` pointer is a userspace buffer whose size is controlled by `blocks`.

## Test/Build Signals
Useful signals include compiling V4L2 applications, ioctl tests for crop/compose selection, EDID get/set tests, and compatibility builds that still reference the old alias names outside `__KERNEL__`.
