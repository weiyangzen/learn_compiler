# Research: sources/linux/drivers/media/platform/qcom/venus/venc_ctrls.c

## Purpose
This file registers and services the V4L2 encoder controls for the Qualcomm Venus encoder. It stores user-selected codec policy in `inst->controls.enc`, validates control combinations, and applies selected dynamic controls to an active HFI session.

## Important APIs/data structures
`venc_ctrl_init()` builds the per-instance `v4l2_ctrl_handler` and creates bitrate, profile, level, QP, GOP, B-frame, slice, rate-control, LTR, HDR10, intra-refresh, AUD, constant-quality, frame-skip, and hierarchical coding controls. `venc_ctrl_ops` routes set/get operations to `venc_op_s_ctrl()` and `venc_op_g_volatile_ctrl()`. `venc_calc_bpframes()` converts GOP size plus consecutive B-frame requests into P/B frame counts. `dynamic_bitrate_update()` sends `HFI_PROPERTY_CONFIG_VENC_TARGET_BITRATE` while streaming.

## Control flow
During encoder open, `venc_ctrl_init()` initializes the handler, creates all supported controls, checks handler errors, and runs `v4l2_ctrl_handler_setup()` to populate default values into `struct venc_controls`. Later, `venc_op_s_ctrl()` updates cached fields and, for selected controls, locks `inst->lock` and sends immediate HFI updates when both queues are streaming. Volatile `V4L2_CID_MIN_BUFFERS_FOR_OUTPUT` queries firmware input-buffer requirements through `venus_helper_get_bufreq()`.

## Dependencies
The file depends on V4L2 controls, Venus `core.h`, `helpers.h`, `venc.h`, HFI property IDs and payload structs reachable through the Venus headers, and codec/control constants from V4L2. Runtime dynamic updates depend on the active HFI session established by `venc.c`.

## Integration points
The cached control values are consumed by `venc_set_properties()` in `venc.c` when starting or reconfiguring a session. Dynamic bitrate, sequence-header mode, force-key-frame, LTR mark, and LTR use controls integrate directly with firmware while streaming. The HDR10 compound controls feed HEVC Main10 SEI setup.

## Risks
Many controls are accepted independently but only meaningful for particular codecs or firmware versions, so invalid combinations must be rejected early or ignored consistently. GOP/B-frame conversion can reject user values that do not produce an exact P/B distribution. Hierarchical coding controls are exposed only for HFI v4/v6, and layer bitrate updates assume valid layer IDs. Dynamic HFI property updates are lock-protected but still depend on a live, non-error session.

## Test/build signals
Build signals include successful control creation with the expected handler count and no missing V4L2/HFI constants. Runtime signals include `v4l2-ctl --list-ctrls` showing the controls, successful default setup on open, `S_CTRL` rejection of invalid B-frame or H.264 8x8/profile combinations, dynamic bitrate/keyframe/LTR updates during streaming, and correct volatile minimum-buffer reporting after session initialization.
