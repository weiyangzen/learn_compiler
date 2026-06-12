# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vbi-cap.c

## Purpose
`vivid-vbi-cap.c` implements raw and sliced VBI capture support. It sets VBI formats, fills generated VBI data, owns the capture vb2 queue operations, and reports sliced VBI capabilities.

## Important APIs/Data Structures
Exports include `vivid_vbi_cap_qops`, `vivid_raw_vbi_cap_process()`, `vivid_sliced_vbi_cap_process()`, VBI format ioctls, `vivid_fill_service_lines()`, and `vidioc_g_sliced_vbi_cap()`. Key structures are `struct v4l2_vbi_format`, `struct v4l2_sliced_vbi_format`, `struct v4l2_sliced_vbi_data`, and `struct vivid_vbi_gen_data`.

## Control Flow
Format helpers choose 525/625-line timing based on current standard. Buffer processing fills sliced data through `vivid_vbi_gen_sliced()`, optionally overrides looped WSS/CC data from VBI output, clears invalid-signal output, and converts to raw samples when requested. Queue start/stop delegates to the shared capture kthread. Sliced format ioctls mask requested service sets to what the current standard supports.

## Dependencies
It depends on vivid core, capture kthread API, VBI generator, video common standard helpers, vb2, and V4L2 VBI constants.

## Integration Points
The capture kthread calls raw/sliced process functions. VBI output loopback populates fields consumed here. The shared `vidioc_g_sliced_vbi_cap()` also reports output-side capabilities depending on video device direction.

## Risks
The raw format setter condition `if (f->type != V4L2_BUF_TYPE_VBI_CAPTURE && vb2_is_busy(...))` permits busy-queue changes when type matches, which is unusual and worth checking against intended behavior. Service-line indexing is standards-specific. Loopback overrides must remain aligned with output processing.

## Test/Build Signals
Runtime tests include raw and sliced VBI capture, 525 vs 625 service lines, invalid signal blanking, output-to-capture CC/WSS loopback, and busy queue format behavior.
