# Research: sources/linux/drivers/media/platform/qcom/iris/iris_ctrls.c

## Purpose
`iris_ctrls.c` maps platform firmware capabilities to V4L2 controls and maps control values back into HFI properties. It is the main translation layer between userspace encoder/decoder control IDs and firmware configuration packets.

## Important APIs/data structures
Exports include `iris_ctrls_init()`, `iris_session_init_caps()`, many `iris_set_*()` property setters, and `iris_set_properties()`. Important helpers map V4L2 control IDs to `enum platform_inst_fw_cap_type`, compute firmware ports, and enforce dynamic-control rules. It uses `struct platform_inst_fw_cap`, `struct v4l2_ctrl_handler`, `struct iris_hfi_command_ops`, HFI gen1/gen2 property IDs, and QP/profile/rate-control structures.

## Control flow
Session capability initialization copies decoder and encoder capability tables from platform data into `core->inst_fw_caps_*`, special-casing `PIPE` to platform pipe count. Control initialization creates V4L2 standard or menu controls for every supported capability and adds min-buffer controls. `iris_op_s_ctrl()` rejects unsupported or non-dynamic changes while streaming, marks a cap as client-set, stores the new value, and invokes the cap setter if streaming. `iris_set_properties()` first sends static config parameters, then walks all caps and calls each configured setter.

## Dependencies
The file depends on Linux types, V4L2 m2m/vb2 queue state, `iris_platform_common.h`, `iris_hfi_gen1_defines.h`, `iris_hfi_gen2_defines.h`, and `iris_instance.h`.

## Integration points
Platform data chooses which caps exist, their ranges, HFI IDs, and setter callbacks. HFI gen1/gen2 command ops provide the `session_set_property()` transport. Stream-on paths call `iris_set_stage()`, `iris_set_pipe()`, and `iris_set_properties()` to program firmware.

## Risks
The control-to-cap mapping must stay aligned with platform capability arrays. Some setters silently return 0 when a control does not apply, so missing firmware updates can be hard to detect. Rate-control, entropy, QP packing, and header-mode translations differ between gen1 and gen2 and can regress codec compliance.

## Test/build signals
Compile with encoder controls enabled and exercise `v4l2-ctl --list-ctrls`, static controls before streaming, dynamic controls while streaming, bitrate/peak bitrate interactions, H264/HEVC QP controls, header mode, rotation/flip, and intra-refresh period behavior.
