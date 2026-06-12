# Research: sources/linux/drivers/media/platform/qcom/iris/iris_platform_gen1.c

## Purpose
This file defines Gen1 Iris/Venus-style platform data for SM8250 and SC7280. It supplies codec format tables, firmware capability defaults, bandwidth and clock/reset tables, secure memory layout, internal buffer type lists, and exported `iris_platform_data` instances.

## Important APIs/data structures
Important objects are `platform_fmts_sm8250_dec`, `inst_fw_cap_sm8250_dec`, `inst_fw_cap_sm8250_enc`, `platform_inst_cap_sm8250`, `sm8250_data`, and `sc7280_data`. The encoder capability table covers H.264/HEVC profiles and levels, header mode, bitrate, rate control, frame skip, GOP, entropy mode, and QP ranges using Gen1 HFI property IDs.

## Control flow
There is one local register callback, `iris_set_sm8250_preset_registers()`, which writes a preset register during core initialization. All other behavior is table driven: probe binds the selected `iris_platform_data`, HFI initialization uses Gen1 operations, VPU power uses `iris_vpu2_ops`, and buffer sizing routes through `iris_vpu_buf_size`.

## Dependencies
The file depends on Gen1 HFI headers, control setters in `iris_ctrls`, resource definitions, VPU common/buffer code, and the SC7280 fragment header.

## Integration points
`iris_probe.c` exposes SM8250/SC7280 only when `CONFIG_VIDEO_QCOM_VENUS` is not enabled. `iris_session_init_caps()` consumes the firmware capability arrays. Stream-on paths use the platform internal buffer lists for decoder and encoder setup.

## Risks
SC7280 reuses most SM8250 data but changes clocks, OPP domains, firmware, VPP pipe count, `no_aon`, and core limits. Reuse makes drift easy if later hardware-specific limits differ. Gen1 property IDs must not be mixed with Gen2 setters.

## Test/build signals
Compile tests should cover both with and without `CONFIG_VIDEO_QCOM_VENUS`. Runtime signals are successful probe, firmware boot, V4L2 control exposure, H.264/HEVC/VP9 decode, H.264/HEVC encode, and SC7280 single-pipe operation.
