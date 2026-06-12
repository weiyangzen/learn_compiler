# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-subdev.h

## Purpose
This header defines the shared IPU6 ISYS subdevice wrapper and declares common helpers for formats, routing, and initialization. It keeps CSI-2 and other ISYS subdevice implementations aligned on a common media-controller contract.

## Important APIs/Data Structures
`struct ipu6_isys_subdev` embeds `struct v4l2_subdev`, a back pointer to `struct ipu6_isys`, a zero-terminated supported-code table, media pads, a control handler, an optional `ctrl_init()` callback, and `source` for the SSI stream source. `to_ipu6_isys_subdev()` converts from generic V4L2 subdevs to this wrapper.

## Control Flow
Subdevice implementations allocate and fill the wrapper, set supported media-bus codes and optional control initialization, then call `ipu6_isys_subdev_init()`. Format and routing operations can delegate to the declared common functions. Cleanup releases media entity and control-handler resources through `ipu6_isys_subdev_cleanup()`.

## Dependencies
The header depends on V4L2 subdevs, V4L2 controls, media entities, and container macros. It forward-declares `struct ipu6_isys` to avoid exposing the full ISYS core definition to every user.

## Integration Points
The video and queue layers use `ipu6_isys_get_src_stream_by_src_pad()` and media-bus conversion helpers when validating links and creating firmware stream configurations. CSI-2 code uses the wrapper to connect ISYS-specific state with standard V4L2 subdevice operations.

## Risks
The `source` field uses `-1` as an unset sentinel; callers must treat it as invalid before stream setup. The supported-code table must be zero-terminated or enumeration will read beyond the array.

## Test/Build Signals
Compilation confirms that subdevice implementations can share the wrapper without circular include breakage. Runtime signals are correct media graph pads, stream routing, enumerated bus codes, and control handler initialization for subdevices that define controls.
