# Research: sources/linux/drivers/media/pci/ivtv/ivtv-controls.h

## Purpose
`ivtv-controls.h` declares the control-operation objects and timing helper implemented in `ivtv-controls.c`. It is the public internal interface used by driver initialization and other ivtv modules to attach V4L2/cx2341x controls to an `ivtv` instance.

## Important APIs/Data Structures
- `extern const struct cx2341x_handler_ops ivtv_cxhdl_ops` supplies callbacks for the cx2341x MPEG control handler.
- `extern const struct v4l2_ctrl_ops ivtv_hdl_out_ops` supplies callbacks for ivtv decoder output controls.
- `int ivtv_g_pts_frame(struct ivtv *itv, s64 *pts, s64 *frame)` reads or queries decoder timing state.

## Control Flow
The header itself has no control flow. `ivtv-driver.c` assigns `itv->cxhdl.ops = &ivtv_cxhdl_ops`, uses `ivtv_hdl_out_ops` while creating decoder controls, and the V4L2 control framework later calls into the implementations declared here.

## Dependencies
This header assumes prior visibility of `struct ivtv`, `struct cx2341x_handler_ops`, `struct v4l2_ctrl_ops`, and `s64`, normally through `ivtv-driver.h`. It has only include guards and declarations.

## Integration Points
- Probe and first-open setup use the declared ops to bind control handling to firmware and subdevice state.
- Any module that needs decoder PTS/frame values can call `ivtv_g_pts_frame()` through this internal declaration.
- The declaration keeps control implementation separate from stream/file operation code.

## Risks
Because this is a thin internal header, the main risk is declaration drift: changing function signatures or ops object names in `ivtv-controls.c` without updating this file breaks build integration. Including it without the expected type definitions would also fail compilation.

## Test/Build Signals
Successful driver compilation validates symbol declarations against the implementation. Runtime validation is indirect: control creation in `ivtv_probe()` should succeed, volatile decoder timing controls should work, and audio/VBI/video control changes should reach firmware or subdevices.
