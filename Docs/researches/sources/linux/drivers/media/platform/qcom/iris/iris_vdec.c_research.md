# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vdec.c

## Purpose
This file implements decoder-specific V4L2 behavior: default instance format setup, decoder format enumeration/validation, try/set format, event subscription, source-change notification, stream-on sequencing, qbuf conversion, and decoder START/STOP command handling.

## Important APIs/data structures
Key functions are `iris_vdec_inst_init()`, `iris_vdec_enum_fmt()`, `iris_vdec_try_fmt()`, `iris_vdec_s_fmt()`, `iris_vdec_validate_format()`, `iris_vdec_subscribe_event()`, `iris_vdec_src_change()`, `iris_vdec_streamon_input()`, `iris_vdec_streamon_output()`, `iris_vdec_qbuf()`, `iris_vdec_start_cmd()`, and `iris_vdec_stop_cmd()`. Capture formats are NV12 and QC08C; compressed output formats come from platform data.

## Control flow
Instance init allocates source/destination formats, sets H.264/NV12 defaults, initializes buffer counts/sizes, copies decoder firmware caps, and initializes controls. Set-format updates codec, alignment, output sizing, colorimetry, and crop. Input stream-on sets properties, allocates persistent/internal buffers, and starts input processing. Output stream-on sets capture config, prepares internal buffers, starts output, then queues internal buffers.

## Dependencies
It depends on V4L2 event/mem2mem, Iris controls, buffers, power, instance state, and VPU buffer sizing.

## Integration points
`iris_vidc.c` dispatches decoder ioctls here. `iris_vb2.c` invokes streamon and qbuf paths. HFI ops handle firmware config, drain, and resume.

## Risks
Width/height can be zero on decoder output format requests and are replaced with defaults until bitstream parsing. START requires DRC/drain last-buffer state; otherwise the instance is moved to error. Capture format changes while source streaming are constrained to source dimensions.

## Test/build signals
Runtime tests should cover H.264/HEVC/VP9/AV1 enumeration by platform, zero-resolution setup, DRC/source-change event delivery, drain EOS, start-after-last-buffer, and buffer-size recalculation.
