# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource_helpers.c

## Purpose

This file implements shared DCN 3.2 resource policy helpers for MALL allocation, SubVP pipe cleanup, DET allocation, FPO/vblank-stretch eligibility, native-scaling checks, SubVP plus DRR/vblank admissibility, ODM policy propagation into DML pipes, and minimum DCFCLK override. These routines are intended to be called by DCN 3.2-family resource validation and construction code.

## Important APIs/Data Structures

- `dcn32_helper_calculate_mall_bytes_for_cursor` computes cursor MALL allocation in 64 KiB MALL blocks, including color-format dependent bytes per pixel and an extra block for cursor misalignment.
- `dcn32_helper_calculate_num_ways_for_subvp` converts `context->bw_ctx.bw.dcn.mall_subvp_size_bytes` into MALL cache ways, honoring `dc->debug.force_subvp_num_ways` and the resource-pool `calculate_mall_ways_from_bytes` callback.
- `dcn32_merge_pipes_for_subvp` collapses ODM and MPC pipe splits that are not supported in current SubVP handling.
- State-query helpers include `dcn32_all_pipes_have_stream_and_plane`, `dcn32_subvp_in_use`, `dcn32_mpo_in_use`, `dcn32_any_surfaces_rotated`, `dcn32_is_center_timing`, and `dcn32_is_psr_capable`.
- DET policy is implemented by `dcn32_set_det_allocations`, `dcn32_determine_det_override`, and private `override_det_for_subvp`.
- FPO support is checked by `dcn32_can_support_mclk_switch_using_fw_based_vblank_stretch`, with private refresh-rate helpers.
- SubVP admission policy is implemented by `dcn32_subvp_drr_admissable`, `dcn32_subvp_vblank_admissable`, and private `disallow_subvp_in_active_plus_blank`.
- DML patch helpers include `dcn32_update_dml_pipes_odm_policy_based_on_context` and `dcn32_override_min_req_dcfclk`.

## Control Flow

The MALL cursor path reads the current pipe cursor attributes, adjusts size for cursor format, checks cursor enable state and the hardware cursor buffer threshold, then rounds to whole MALL blocks with an extra block.

The SubVP pipe-merge path scans every pipe in `context->res_ctx.pipe_ctx`. ODM secondary pipes are detached from their `prev_odm_pipe`/`next_odm_pipe` chain, DSC is released when present, and plane/stream resources are zeroed. MPC split pipes with a matching top pipe plane are detached from top/bottom links and cleared.

DET allocation starts by counting non-phantom streams. It splits 18 DET segments across streams, then across planes, then across multiple pipes driving the same plane. `override_det_for_subvp` narrows a specific two-stream high-refresh case where one stream is 1920x1080. Single-pipe configs instead use maximum DET unless unbounded requesting is enabled for non-linear, single-plane surfaces.

FPO eligibility exits early on disabled FAMS, missing DMUB mclk switching support, DML shutdown state, too many streams, missing planes, EDID panel patch disablement, refresh rate below 120 Hz, failed vblank-stretch range, missing FreeSync allowance, or blocked gaming VRR. Two-display cases use FPU-wrapped candidate selection and vactive-pipe detection.

SubVP plus DRR/vblank admission scans OPP-head DPP pipes, counts SubVP and non-SubVP master pipes, rejects 1080p SubVP active-plus-blank cases, tracks PSR capability, detects DRR-capable streams, computes refresh rate, and checks DML DRAM clock-change support for the vblank path.

## Dependencies

The file includes `dcn32/dcn32_resource.h`, `dcn20/dcn20_resource.h`, DML DCN32 utility/FPU headers, and private DC state and stream headers. It depends on `struct dc`, `struct dc_state`, `struct pipe_ctx`, `display_e2e_pipe_params_st`, DML `vba_vars_st`, SubVP stream typing helpers, resource pipe-type helpers, DML FPU wrappers, and release helpers such as `dcn20_release_dsc`.

## Integration Points

- Resource function tables call these helpers for bandwidth validation support, DML pipe patching, SubVP/MALL calculations, and pipe management.
- DML pipe arrays receive DET overrides and ODM combine policy updates from the current resource context.
- DC debug options strongly influence behavior: forced SubVP ways, unbounded requesting disablement, FAMS disable flags, FPO vactive margins, gaming VRR policy, and SubVP feature toggles.
- DMUB/FPO integration is visible through `dc->caps.dmub_caps.mclk_sw`, firmware-based mclk switching flags, and panel EDID patch checks.
- SubVP admission integrates with DML's `DRAMClockChangeSupport` matrix and with stream-level VRR/FreeSync/PSR state.

## Risks

- Many helpers assume pipes with streams have valid nested stream, plane, sink, link, hubp, and timing fields. Badly formed contexts can lead to null dereferences.
- DET allocation relies on a fixed 18-segment policy and implicit ordering between resource pipes and populated DML pipes; mismatched pipe ordering can assign overrides to the wrong DML entry.
- `dcn32_merge_pipes_for_subvp` mutates pipe topology and clears resource structs; incorrect call timing could lose resources needed by later validation.
- FPO and SubVP policies embed specific thresholds, such as 120 Hz, 1080p rejection, cursor buffer size, and vblank margins. These are sensitive to firmware and DML expectations.
- FPU-wrapped calls must remain inside `DC_FP_START`/`DC_FP_END`; moving them outside can violate kernel FPU usage constraints.

## Test/Build Signals

- Compile signals include successful resolution of DML FPU helpers, private state helpers, `div_u64`, SubVP enum values, and resource pipe-type helpers.
- Functional signals should include cursor MALL sizing across cursor formats, single-pipe and multi-pipe DET allocation, SubVP with ODM/MPC split cleanup, FPO single-display and two-display admission, SubVP plus DRR/vblank admission, and DML ODM policy updates for 1, 2, and 4 ODM slices.
- Regression-prone scenarios are MPO streams, PSR-capable secondary displays, 1920x1080 SubVP candidates, VRR gaming streams, rotated surfaces, and contexts with phantom SubVP streams.
