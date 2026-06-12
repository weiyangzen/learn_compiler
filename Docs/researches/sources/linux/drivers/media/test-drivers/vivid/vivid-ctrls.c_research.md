# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-ctrls.c

## Purpose
`vivid-ctrls.c` builds the V4L2 control model for the vivid test driver. It defines custom control IDs, `v4l2_ctrl_config` descriptors, control operation callbacks, and `vivid_create_controls()`/`vivid_free_controls()` for wiring per-device handlers into video, VBI, radio, SDR, metadata, framebuffer, and touch video devices.

## Important APIs/Data Structures
Important APIs are `vivid_create_controls()`, `vivid_free_controls()`, and many static `.s_ctrl`/`.g_volatile_ctrl` callbacks. The key data structures are `struct v4l2_ctrl_handler`, `struct v4l2_ctrl_config`, `struct v4l2_ctrl_ops`, and state stored in `struct vivid_dev`, including handler fields, control pointers, input/output routing arrays, error-injection flags, radio RDS controls, and TPG settings.

## Control Flow
Control creation initializes separate handlers, creates general/user/video/streaming/domain-specific controls, conditionally adds controls based on device capabilities, checks handler errors, clusters related controls, and attaches handlers to `video_device` instances. Runtime control callbacks update test pattern generator state, signal modes, routing maps, framebuffer clearing, error injection flags, radio/SDR/metadata state, and hotplug/power-present controls.

## Dependencies
The file depends on V4L2 control/event/common APIs, `vivid-core.h`, video capture/output helpers, radio common helpers, and OSD framebuffer clearing. It calls TPG setters, vb2 queue error helpers, CEC invalidation, workqueue scheduling, and source-change notification helpers provided outside this file.

## Integration Points
Every vivid sub-device receives controls through this file. Capture/output kthreads consume streaming flags and error-injection state. Format/routing code observes crop/compose/scaler and signal-mode state. Radio RX/TX files share the RDS mode controls. Metadata capture uses PTS/SCR generation controls.

## Risks
The file is a high-coupling control hub: adding controls requires consistent handler capacity, control pointers, capability checks, and free paths. HDMI/S-Video routing mutates global skip masks and cross-instance output mappings, so locking and workqueue ordering are sensitive. Error-injection controls intentionally destabilize streaming and can mask unrelated failures.

## Test/Build Signals
Compile signals include unresolved control IDs, missing handler fields in `struct vivid_dev`, and signature mismatches with V4L2 control APIs. Runtime signals are `v4l2-ctl --list-ctrls`, `v4l2-compliance`, exercising injected queue/streaming errors, toggling routing controls, and confirming controls appear only on matching device capabilities.
