# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vid-cap.h

## Purpose
Declares the capture-side public surface of vivid video support. It exposes capture queue operations, capture format helpers, input/audio/tuner ioctl handlers, timing/standard/EDID handlers, and frame interval enumeration to the vivid core ioctl registration code.

## Important APIs/Data Structures
The header exports `vivid_vid_cap_qops`, `vivid_standard`, and `vivid_ctrl_standard_strings`. Function declarations cover state refresh (`vivid_update_quality`, `vivid_update_format_cap`, `vivid_update_outputs`, `vivid_update_connected_outputs`), aspect reporting (`vivid_get_video_aspect`), video format ioctls, overlay format ioctls, input and audio ioctls, tuner/frequency ioctls, standard and DV timing setters, EDID setter, frame-size/frame-interval enumeration, and stream-parameter get/set.

## Control Flow
There is no executable control flow in the header. It defines the call graph expected by the vivid core: queue operations are installed during video device setup, ioctl handlers are selected based on capture capabilities, and update helpers are called after input, standard, timing, EDID, or connection changes.

## Dependencies
The header relies on V4L2 types such as `struct v4l2_format`, `struct v4l2_selection`, `struct v4l2_tuner`, `struct v4l2_edid`, `struct v4l2_streamparm`, `v4l2_std_id`, and `struct vb2_ops`. It also assumes `struct vivid_dev` and vivid capability helpers are available through including translation units.

## Integration Points
Consumed by vivid core setup, control handling, capture streaming, and related vivid modules that need to refresh capture-side state. It binds `vivid-vid-cap.c` to the rest of the driver without exposing its static helper details.

## Risks
Prototype drift between this header and `vivid-vid-cap.c` breaks the ioctl table or queue setup at build time. Because many handlers share names with standard V4L2 ioctls, incorrect registration can route capture calls to output or overlay logic.

## Test/Build Signals
The strongest signal is a clean vivid build with no missing symbols. Runtime coverage comes from `v4l2-compliance` exercising capture format, selection, input, audio, tuner, standard, DV timing, EDID, frame-size, frame-interval, and stream-parameter paths declared here.
