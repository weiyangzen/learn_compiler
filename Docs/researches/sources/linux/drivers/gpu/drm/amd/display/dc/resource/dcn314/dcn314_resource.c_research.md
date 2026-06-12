# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c

## Purpose

This file implements the DCN 3.1.4 resource pool. It is derived from the DCN31 architecture but switches to DCN314-specific register maps, DCCG, IRQ service, stream encoder, HW sequencer, DML FPU helpers, DSC count, downscale limits, power defaults, and bandwidth validation behavior.

The file constructs all hardware resources, publishes display capabilities, wires the resource function table, wraps DCN314 DML/bounding-box helpers, supports HPO DP encoders and DPIA preference, and handles teardown for the embedded `struct resource_pool`.

## Important APIs and Data Structures

- `struct dcn314_resource_pool` wraps `struct resource_pool base` and is downcast by `TO_DCN314_RES_POOL`.
- `res_cap_dcn314` declares four timing generators/OPPs/video planes, five audio and stream encoder resources, five DIG link encoders, four HPO DP stream encoders, two HPO DP link encoders, five PLLs/DDCs, one DWB, sixteen VMIDs, two MPC 3D LUTs, and four DSCs.
- `plane_cap` supports ARGB8888, NV12, FP16, and P010, with ARGB8888 downscale limited to 4:1 while NV12/FP16 retain 6:1-class values.
- `debug_defaults_drv` contains DCN314 power and programming defaults: Z-state interface settings, PSR/replay skip behavior, power-gate defaults, root clock optimization bits, seamless boot ODM combine, DSC power-gate disable, minimum display clock, DML2 disabled, and memory low-power bits.
- `res_create_funcs` reuses DCN31 audio/HPO factories but selects `dcn314_stream_encoder_create()` and `dcn314_hwseq_create()`.
- `dcn314_res_pool_funcs` uses DCN31 link encoder creation/assignment and several DCN31 helpers, but overrides validation, DML pipe population, bounding-box update, panel defaults, preferred DPIA engine selection, and tiling behavior.
- `dcn314_get_preferred_eng_id_dpia()` maps DPIA indexes to preferred engine IDs.

## Control Flow

`dcn314_create_resource_pool()` allocates `struct dcn314_resource_pool`, calls `dcn314_resource_construct()`, and returns the embedded base on success. The constructor sets BIOS scratch registers, resource caps, resource funcs, DC config/caps, color pipeline caps, maximum display clock at vmin, HPO/PCON/eDP DSC support, seamless ODM support, host-router/DPIA caps, LTTPR policy, debug defaults, and VM helper state.

Before object creation it also forces DPP/HUBP power-gating disabled and clears root clock optimization after loading debug defaults. It creates five PLL clock sources and a DP clock source, DCCG through `dccg314_create()`, IRQ service through `dal_irq_service_dcn314_create()`, HUBBUB, DIO, per-pipe HUBPs/DPPs, OPPs, timing generators, DMUB PSR, DMUB replay, ABMs, MPC, four DSCs, DWB/MMHUBBUB, AUX and I2C resources, then sets `usb4_dpia_count` to four. Generic `resource_construct()` creates audio, classic stream encoders, HPO DP encoders, virtual links, and 3D LUT resources. The tail constructs the DCN314 hardware sequencer, publishes plane caps, sets ODM combine capacity, installs cap funcs, and copies `dcn3_14_ip.max_num_dpp` into `dc->dcn_ip`.

`dcn314_populate_dml_pipes_from_context()` delegates all pipe population to `dcn314_populate_dml_pipes_from_context_fpu()` under an FPU guard. `dcn314_update_bw_bounding_box()` similarly wraps `dcn314_update_bw_bounding_box_fpu()`. `dcn314_validate_bandwidth()` allocates DML pipe params, calls `dcn30_internal_validate_bw()` with self-refresh-only support disabled, runs watermark/DLG calculation only in programming validation mode, logs DML status on failure, frees the pipe array, and returns DC status.

Destruction mirrors DCN31-style cleanup, including classic stream encoders, HPO stream/link encoders and children, DSCs, MPC, HUBBUB, DIO, pipe objects, AUX/I2C resources, OPPs, timing generators, writeback resources, audio, clock sources, 3D LUTs, DP clock source, ABMs, PSR, replay, and DCCG.

## Dependencies

The file depends on DCN31 and DCN314 init/resource headers, DCN314 DCCG, IRQ, OPTC, stream encoder, HWSEQ, and FPU helpers; DCN31 HPO/APG/VPG/AFMT/link encoder/panel helpers; common DCN20/DCN30 resource helpers; DCE audio/clock/AUX/I2C and DMUB ABM/PSR/replay helpers; DML DCN314 VBA definitions; generated DCN314 and DPCS register headers; VM helper; and link encoder configuration.

## Integration Points

The exported APIs are `dcn314_create_resource_pool()` and `dcn314_validate_bandwidth()`. The resource callback table integrates DCN314 with generic DC validation, stream/plane management, link encoder assignment, DP encoder switching through the DCN31 helper, DML pipe setup, bounding-box updates, and default panel configuration. DML integration is through `dcn3_14_ip` and `dcn3_14_soc`; hardware programming integration is through DCN314-specific sequencer and stream encoder constructors.

## Risks

This file intentionally reuses many DCN31 helpers, so any DCN314 divergence must be captured by the overridden callbacks and caps. `dcn314_validate_bandwidth()` passes a different self-refresh support flag than DCN31, which can change validation results for low-power display scenarios. Debug defaults are modified after assignment, so reviewers must check both the static defaults and constructor overrides. HPO and DPIA counts must remain consistent with link encoder config and preferred-engine mapping. The ARGB downscale cap differs from other formats, so validation and user-visible scaling behavior can diverge by pixel format.

## Test and Build Signals

Build coverage should include DCN314 generated register headers, DCCG/IRQ/HWSEQ/stream encoder symbols, DCN31 helper reuse, FPU helper availability, and callback signatures. Runtime tests should cover four-pipe bring-up, four-DSC allocation, HPO DP and DPIA links, preferred DPIA engine assignment, PSR/replay, seamless ODM, validation failures and successes, DML pipe population through the DCN314 FPU helper, bounding-box updates, power-management defaults, AUX/I2C probing, writeback, and teardown after injected constructor failures.
