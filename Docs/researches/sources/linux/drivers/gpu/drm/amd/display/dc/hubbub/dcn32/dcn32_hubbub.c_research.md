# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn32/dcn32_hubbub.c

## Purpose
This file implements DCN3.2 Hubbub behavior. It handles CRB initialization, DET and COMPBUF sizing, request-rate limiting, SDP control, urgent/stutter/pstate/USR watermark programming, watermark state readback, MALL state readout, initialization, and constructor wiring.

## Important APIs/Data Structures
- `dcn32_init_crb`, `dcn32_program_det_size`, and `dcn32_program_compbuf_size` manage DET and COMPBUF allocation in 64 KB CRB segments.
- `hubbub32_set_request_limit` computes a request-rate limit from memory channel count and words per channel, clamps to 12 bits, and programs `SDPIF_REQUEST_RATE_LIMIT`.
- `hubbub32_program_urgent_watermarks`, `hubbub32_program_stutter_watermarks`, `hubbub32_program_pstate_watermarks`, and `hubbub32_program_usr_watermarks` program watermark sets A-D.
- `hubbub32_force_usr_retraining_allow` controls USR retraining force bits.
- `hubbub32_program_watermarks` sequences all watermark classes, handles debug-driven stutter disable around watermark raises for specific ASIC revisions, restores stutter on lowering, and applies USR force debug state.
- `hubbub32_wm_read_state` reads A-D watermark registers into `struct dcn_hubbub_wm`.
- `hubbub32_get_mall_en` reports MALL-in-use only when both MALL enable and prefetch completion are set.
- `hubbub32_funcs` exposes the implementation through `struct hubbub_funcs`.

## Control Flow
The constructor stores context and register metadata and installs `hubbub32_funcs`. Initialization enables or disables clock gates according to debug flags, sets SDPIF control to DC, configures SDPIF outstanding request count, and sets arbiter outstanding request values. Watermark programming optionally disables stutter and gives SDP control to DF before raising watermarks, updates the individual watermark classes with `safe_to_lower` gating, then restores self-refresh and SDP control when lowering is safe.

## Dependencies
- Includes DCN30/DCN32 Hubbub headers, `dm_services.h`, `reg_helper.h`, and `dal_asic_id.h`.
- Reuses common helpers such as `hubbub3_init_dchub_sys_ctx`, `hubbub2_init_vm_ctx`, `hubbub3_get_dcc_compression_cap`, `hubbub2_get_dchub_ref_freq`, `hubbub1_allow_self_refresh_control`, `hubbub3_force_pstate_change_control`, and `hubbub3_read_reg_state`.
- ASIC revision checks use `ASICREV_IS_GC_11_0_0` and `ASICREV_IS_GC_11_0_3`.

## Integration Points
- Provides DCN32-specific entries for display resource construction.
- Integrates with display mode validation through DCC capability callbacks inherited from DCN3.
- Integrates with bandwidth/power sequencing via watermarks, stutter control, pstate change, USR retraining, and request-rate limits.
- MALL state is exposed through the function table for higher-level display logic.

## Risks
- `convert_and_clamp` silently clamps instead of asserting, so overly large watermarks can hide a configuration issue.
- DET plus COMPBUF capacity still asserts in the COMPBUF path; invalid CRB sizing can fail hard.
- Stutter-disable sequencing is limited to selected ASIC revisions, so revision checks must remain accurate.
- SDP outstanding request settings must be restored by zero frame buffer mode paths outside this file as noted by comments.

## Test/Build Signals
- Build failures usually indicate missing DCN32 register fields or function-table members.
- Runtime checks should watch `CONFIG_ERROR`, DET/current waits, watermark pending behavior, MALL prefetch state, request-rate limit programming, and stutter transitions around watermark updates.
