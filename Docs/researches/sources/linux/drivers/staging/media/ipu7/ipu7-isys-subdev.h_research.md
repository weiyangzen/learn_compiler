# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-subdev.h

## Purpose
This header defines the common ISYS V4L2 subdevice wrapper and declares shared format/routing helpers. It abstracts the repeated media-entity, pad, control, and supported-code setup used by IPU7 bridge subdevices such as CSI2 receivers.

## Important APIs/Data Structures
- `struct ipu7_isys_subdev` embeds `struct v4l2_subdev`, the owning `ipu7_isys`, supported media-bus codes, pad array, control handler, optional control initializer, and SSI source id.
- `to_ipu7_isys_subdev()` converts a generic V4L2 subdev pointer to the wrapper.
- Declared helpers cover MIPI data-type conversion, Bayer detection/order conversion, format set/enumeration, routing, active-state format lookup, initialization, and cleanup.

## Control Flow
The header has no runtime logic. It defines the state that CSI2 setup populates during probe and that video/queue code queries during stream configuration.

## Dependencies
It includes Linux container helpers and V4L2/media entity/control headers. It forward-declares `struct ipu7_isys` to avoid pulling in the complete ISYS object.

## Integration Points
`ipu7-isys-csi2.h` embeds this wrapper in `struct ipu7_isys_csi2`. `ipu7-isys-csi2.c` wires the helper functions into subdevice pad operations. `ipu7-isys-video.c` uses `source` and active pad format helpers to bind firmware streams to CSI ports and formats.

## Risks
The `source` field is a signed stream-source sentinel where `-1` means unset; consumers must validate it before using it as a port id. The supported-code list must be zero-terminated because enumeration and format selection iterate until a zero value. Optional control setup requires `ctrl_init` and `nr_ctrls` to stay consistent.

## Test/Build Signals
Compiler coverage validates declarations and wrapper conversions. Runtime graph tests should show subdev nodes with initialized pads, default routing, and enumerated media-bus codes.
