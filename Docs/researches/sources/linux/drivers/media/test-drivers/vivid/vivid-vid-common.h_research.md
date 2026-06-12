# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vid-common.h

## Purpose
Declares the shared vivid video helpers used by capture and output code. It is the common interface for format conversion, DV timing capability, format lookup, loopback routing, source-change events, selection adjustment, common V4L2 format/timing/EDID ioctls, and event subscription.

## Important APIs/Data Structures
Defines `fmtfunc` as the callback signature for format wrappers. Declares `fmt_sp2mp`, `fmt_sp2mp_func`, `vivid_dv_timings_cap`, `vivid_get_format`, `vivid_input_is_connected_to`, `vivid_output_is_connected_to`, `vivid_vid_can_loop`, `vivid_send_source_change`, `vivid_send_input_source_change`, `vivid_vid_adjust_sel`, `vivid_enum_fmt_vid`, `vidioc_g_std`, `vidioc_g_dv_timings`, `vidioc_enum_dv_timings`, `vidioc_dv_timings_cap`, `vidioc_g_edid`, and `vidioc_subscribe_event`.

## Control Flow
The header contains no runtime logic. It establishes that capture/output code can share multi-planar conversion, input/output routing checks, and common V4L2 ioctl handlers while keeping the actual logic in `vivid-vid-common.c`.

## Dependencies
Depends on V4L2 `struct file`, `struct v4l2_format`, `struct v4l2_fmtdesc`, `struct v4l2_dv_timings`, `struct v4l2_edid`, `struct v4l2_fh`, and vivid-local `struct vivid_dev`/`struct vivid_fmt` definitions made visible by including code.

## Integration Points
Included by the vivid capture and output implementation files and by vivid core code that installs common ioctl handlers. It is the compile-time boundary for the common video support module.

## Risks
Any mismatch between prototypes and implementations breaks ioctl registration or common helper calls. The `fmtfunc` abstraction assumes helpers accept mplane `struct v4l2_format` objects; misuse can silently copy wrong fields back to single-planar callers.

## Test/Build Signals
Clean build of vivid capture/output objects is the primary signal. Runtime signals include successful single-planar wrapper behavior, shared EDID/timing ioctl coverage, and consistent format enumeration between capture and output paths.
