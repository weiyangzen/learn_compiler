# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-core.h

## Purpose
`vivid-core.h` defines the shared constants, enums, structures, globals, and helpers for the vivid virtual video test driver. It is the central state contract used by vivid core and all feature modules.

## Important APIs/Data Structures
Constants define limits for inputs, outputs, buffers, scaling, image size, TV frequencies, SDR buffer size, HDMI/S-Video counts, menu size, and device count. `struct vivid_fmt` describes a V4L2 format, color encoding, overlay support, plane layout, data offsets, and bit depth. `struct vivid_buffer` wraps `vb2_v4l2_buffer` with a list node.

Enums describe input type (`WEBCAM`, `TV`, `SVID`, `HDMI`), signal mode, and colorspace choices. `struct vivid_cec_xfer` stores pending CEC transfers. `struct vivid_dev` is the main per-instance state object and contains V4L2/media devices, control handlers, video_device nodes, capability bits, topology mappings, controls, framebuffer state, error injection state, input/output configuration, TPG and queue state, capture/output/SDR/touch kthreads, radio/RDS state, CEC state, and metadata flags.

Inline helpers classify the current input/output type, such as `vivid_is_webcam()`, `vivid_is_tv_cap()`, `vivid_is_svid_cap()`, `vivid_is_hdmi_cap()`, `vivid_is_sdtv_cap()`, `vivid_is_svid_out()`, and `vivid_is_hdmi_out()`.

## Control Flow
Feature modules include this header to access and mutate the shared `struct vivid_dev`. Core initialization fills topology, capabilities, formats, controls, queues, and thread state; streaming modules consume the active lists and timing counters; ioctl handlers read the current input/output type through inline helpers.

## Dependencies
The header depends on framebuffer declarations, workqueues, CEC, videobuf2-v4l2, V4L2 devices/controls, the V4L2 test pattern generator, and vivid VBI/RDS generator headers. Some fields are conditional on media controller and OSD configuration.

## Integration Points
Almost every vivid source module uses this header. `vivid-core.c` defines many of the extern globals declared here, including device arrays, connected-output menus, skip masks, workqueues, and min/max rectangles. The Makefile's object set provides the modules that operate on this shared state.

## Risks
`struct vivid_dev` is broad and mutable, so unrelated feature modules can accidentally interact through shared fields. Conditional fields must match all compile-time guards in implementation files. Topology arrays have fixed maximum sizes; module parameters must be clamped correctly before indexing.

## Test/Build Signals
Build signals include successful compilation for configurations with media controller, CEC, and OSD toggled. Runtime signals include correct state sharing across controls, queues, CEC routing, input/output selection, format changes, and streaming kthreads.
