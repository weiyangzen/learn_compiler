# Research: sources/linux/drivers/media/platform/qcom/iris/iris_platform_gen2.c

## Purpose
This file defines Gen2+ Iris platform data for SM8550, SM8650, SM8750, and QCS8300. It provides codec format exposure, large decoder/encoder firmware capability tables, HFI property subscription lists, resource tables, UBWC/security configuration, internal buffer type tables, and exported platform descriptors.

## Important APIs/data structures
Important objects include `platform_fmts_sm8550_dec`, `inst_fw_cap_sm8550_dec`, `inst_fw_cap_sm8550_enc`, `platform_inst_cap_sm8550`, `sm8550_data`, `sm8650_data`, `sm8750_data`, and `qcs8300_data`. Gen2 decoder caps include H.264, HEVC, VP9, and AV1 profile/level/tier style properties, bit depth, RAP start, pipe/stage, AV1 film grain and DRAP flags. Encoder caps cover H.264/HEVC profile, level, bitrate/peak bitrate, rate control, QP ranges, rotation, flips, and intra refresh.

## Control flow
The only executable helper is `iris_set_sm8550_preset_registers()`, used through the platform callback. Runtime behavior is otherwise data driven: OF match selects a descriptor, probe installs Gen2 HFI operations, stream setup applies config and subscription property arrays, and buffer sizing dispatches through the selected VPU buffer-size callback.

## Dependencies
The file depends on Gen2 HFI headers, common platform definitions, VPU common/buffer code, and the small QCS8300/SM8650/SM8750 platform fragment headers.

## Integration points
SM8650 mostly shares SM8550 data but changes to `iris_vpu33_ops`, `iris_vpu33_buf_size`, reset tables, and firmware. SM8750 uses `iris_vpu35_ops`. QCS8300 uses reduced instance caps and two VPP pipes. `iris_probe.c` exports all four through device-tree matches.

## Risks
The shared-table pattern reduces duplication but can accidentally carry incorrect caps, clock/reset requirements, or buffer sizing to a newer SoC. AV1-specific volatile and DRAP behavior also affects internal buffer sizes in `iris_vpu_buffer.c`.

## Test/build signals
Build coverage should catch missing header fragments and HFI IDs. Runtime validation needs probe plus decode/encode smoke tests per compatible string, AV1 decode tests on Gen2 platforms, dynamic control tests for encoder properties, and suspend/resume or reset testing for SM8650/SM8750 variants.
