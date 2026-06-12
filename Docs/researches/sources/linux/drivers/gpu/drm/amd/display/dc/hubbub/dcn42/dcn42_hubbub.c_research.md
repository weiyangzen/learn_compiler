# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.c

## Purpose
This file implements DCN4.2 Hubbub behavior. It combines DCN4x-style four-set watermark programming with reused DCN35/DCN401 helpers for readback, init-watermark copying, DCHVM, CRB, DET/COMPBUF segment programming, and arbiter support.

## Important APIs/Data Structures
- `hubbub42_program_urgent_watermarks` programs urgent, fractional flip/nominal bandwidth, and trip-to-memory watermarks for DCN4x sets A-D.
- `hubbub42_program_stutter_watermarks`, `hubbub42_program_pstate_watermarks`, `hubbub42_program_usr_watermarks`, and `hubbub42_program_stutter_z8_watermarks` program SR enter/exit, UCLK/FCLK pstate, USR retraining, and Z8 watermarks for sets A-D.
- `hubbub42_allow_self_refresh_control` implements DCN42-specific self-refresh force control.
- `hubbub42_set_sdp_control` switches SDPIF control between DC and DF.
- `hubbub42_program_watermarks` sequences all watermark classes, handles debug-driven stutter disable around watermark raises, programs arbiter saturation/outstanding/QoS thresholds, restores self-refresh and SDP control when safe, and applies USR force policy.
- `hubbub42_set_request_limit` ignores supplied memory parameters and programs a fixed request-rate limit of 96.
- `dcn42_program_arbiter` updates SDPIF-rate-limit-on-cstate behavior via `DCHUBBUB_HW_DEBUG` bit 5, but intentionally does not program pstate stall threshold because firmware handles it.
- `hubbub42_funcs` binds DCN42 to the generic Hubbub interface.

## Control Flow
Construction stores context and register metadata, installs `hubbub42_funcs`, and derives CRB segments from the provided KB size. Runtime watermark programming first disables stutter and gives SDPIF control to DF when raising watermarks under the debug option, then updates each watermark group with `safe_to_lower` gating. After lowering or when stutter is disabled, self-refresh is restored according to debug state; SDP control is restored on safe lowering.

## Dependencies
- Includes DCN30, DCN31, DCN32, DCN35, DCN401, and DCN42 Hubbub headers plus `dm_services.h` and `reg_helper.h`.
- Reuses `hubbub31_init_dchub_sys_ctx`, `hubbub3_dcc_support_swizzle`, `hubbub2_dcc_support_pixel_format`, `hubbub3_get_dcc_compression_cap`, `hubbub35_wm_read_state`, `hubbub35_get_dchub_ref_freq`, `hubbub35_init_watermarks`, `dcn401_init_crb`, `dcn35_dchvm_init`, `dcn401_program_det_segments`, `dcn401_program_compbuf_segments`, and `dcn401_wait_for_det_update`.
- Uses `struct dml2_display_arb_regs` for arbiter input.

## Integration Points
- DCN42's function table is consumed by display resource construction.
- DCHVM and refclk behavior are inherited from DCN35 paths.
- Segment-based DET/COMPBUF handling is inherited from DCN401 paths.
- Watermarks integrate with DCN4x `union dcn_watermark_set` fields and with debug controls for stutter and USR force.

## Risks
- DCN42 mixes four-set DCN4x watermarks with several reused DCN35/DCN401 helpers; callback compatibility depends on matching register and data-structure expectations.
- The fixed request limit of 96 ignores topology parameters, so changes in memory configuration assumptions require review.
- `dcn42_program_arbiter` intentionally skips pstate stall threshold programming; adding it back would conflict with the firmware-owned behavior noted in the comment.
- Watermark lowering remains pending unless `safe_to_lower` is set, so incorrect sequencing can leave stale high watermarks.

## Test/Build Signals
- Build failures can arise from missing DCN42 register fields, reused helper prototypes, or function-table member mismatch.
- Runtime validation should include four-set watermark programming/readback, stutter-disable sequencing, fixed request-rate programming, DCHVM init, DET/COMPBUF segment updates, and arbiter debug-bit behavior.
