# Research: sources/linux/drivers/media/platform/qcom/iris/iris_venc.c

## Purpose
This file implements encoder-specific V4L2 behavior: default raw/compressed formats, format enumeration and validation, input/output set-format, crop selection, frame-rate parameters, event subscription, stream-on sequencing, qbuf conversion, and encoder START/STOP commands.

## Important APIs/data structures
Key functions are `iris_venc_inst_init()`, `iris_venc_enum_fmt()`, `iris_venc_try_fmt()`, `iris_venc_s_fmt()`, `iris_venc_validate_format()`, `iris_venc_subscribe_event()`, `iris_venc_s_selection()`, `iris_venc_s_param()`, `iris_venc_g_param()`, `iris_venc_streamon_input()`, `iris_venc_streamon_output()`, `iris_venc_qbuf()`, `iris_venc_start_cmd()`, and `iris_venc_stop_cmd()`. Capture compressed formats are H.264/HEVC; output raw formats are NV12/QC08C.

## Control flow
Init allocates formats, sets default H.264 output and NV12 input, initializes crop/rates/scaling dimensions, copies encoder firmware caps, and initializes controls. Raw input format changes update aligned source dimensions, colorimetry, crop, and output dimensions. Capture format changes select codec and support scaling when dimensions differ. Stream-on prepares properties, persistent ARP buffers, internal buffers, and then starts firmware processing.

## Dependencies
It depends on V4L2 event/mem2mem, Iris controls, buffers, power scaling, instance state, and VPU buffer sizing.

## Integration points
`iris_vidc.c` dispatches encoder ioctls and commands. `iris_vb2.c` calls encoder streamon/qbuf. Platform encoder capability tables control exposed V4L2 controls.

## Risks
`iris_venc_s_param()` resets rates to default on validation failures, and only validates core MBPF/MBPS while queues are streaming. Scaling, rotation, and crop directly affect internal buffer sizes. START before drain last-buffer state moves the instance to error.

## Test/build signals
Runtime tests should cover H.264/HEVC encode, crop/scaling, frame interval enumeration, rate setting above limits, drain/START behavior, qbuf power scaling, and colorimetry propagation.
