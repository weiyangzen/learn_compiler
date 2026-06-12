# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn401/dcn401_hubbub.c

## Purpose
This file implements DCN4.01 Hubbub behavior. It introduces DCN4x two-set watermark programming, addr3 DCC support for single and dual-plane surfaces, segment-based DET/COMPBUF programming, arbiter programming hooks, CRB initialization, watermark readback, and constructor wiring.

## Important APIs/Data Structures
- `dcn401_init_crb` reads DET0-DET3 and COMPBUF current segment counts and programs reserved COMPBUF 64B space.
- `hubbub401_program_urgent_watermarks`, `hubbub401_program_stutter_watermarks`, `hubbub401_program_pstate_watermarks`, and `hubbub401_program_usr_watermarks` program DCN4x watermark sets A and B using `watermarks->dcn4x`.
- `hubbub401_init_watermarks` copies set A register values into set B and related alternate stutter/pstate registers.
- `hubbub401_wm_read_state` reads sets A and B into `struct dcn_hubbub_wm`.
- `hubbub401_dcc_support_swizzle` validates addr3 swizzles and determines horizontal/vertical segment order.
- `hubbub401_dcc_support_pixel_format` maps supported graphics/video formats to plane0/plane1 bytes-per-element.
- `hubbub401_det_request_size` computes whether plane0/plane1 need 128B requests based on detile buffer capacity, with special P010 packing adjustment.
- `hubbub401_get_dcc_compression_cap` computes DCC control flags for graphics, luma, and chroma planes.
- `dcn401_program_det_segments`, `dcn401_program_compbuf_segments`, and `dcn401_wait_for_det_update` operate directly in segment units.
- `dcn401_program_arbiter` programs pstate stall threshold and DCHUBBUB debug bit 5 for SDPIF rate-limit-on-cstate behavior.
- `hubbub4_01_funcs` binds these callbacks.

## Control Flow
Construction installs `hubbub4_01_funcs` and stores detile, pixel chunk, and CRB segment sizing. Watermark programming sequences urgent, stutter, pstate, and USR classes, then applies self-refresh and USR force policy. DCC capability first applies global debug and width-limit filters, normalizes effective plane dimensions, validates format and swizzle, computes request-size constraints, and sets the supported DCC control bits. DET and COMPBUF programming update cached segment counts and assert/log if the CRB allocation would exceed capacity.

## Dependencies
- Includes DCN30 and DCN401 Hubbub headers plus `dm_services.h` and `reg_helper.h`.
- Reuses common helpers including `hubbub3_init_dchub_sys_ctx`, `hubbub2_init_vm_ctx`, `hubbub2_get_dchub_ref_freq`, `hubbub1_allow_self_refresh_control`, `hubbub32_force_usr_retraining_allow`, `hubbub32_set_request_limit`, and `hubbub3_read_reg_state`.
- Depends on `struct dml2_display_arb_regs` for arbiter programming.

## Integration Points
- Provides the function table for DCN4.01 resource construction.
- DCC support integrates with surface validation, including addr3 swizzle and dual-plane video formats.
- Segment-based DET/COMPBUF callbacks are used by higher-level allocation logic that already computes segment counts.
- Arbiter programming integrates with DML2 output registers.

## Risks
- DCN4.01 uses two watermark sets while many earlier helpers assume four; copying or reusing code across generations can misaddress registers.
- DCC calculations have multiple format-specific dimension caps and dual-plane heuristics; regressions can disable DCC or choose overly permissive controls.
- `dcn401_program_compbuf_segments` asserts if DET plus COMPBUF exceeds CRB capacity.
- `dcn401_program_arbiter` updates a bit inside `DCHUBBUB_HW_DEBUG`, so field packing assumptions matter.

## Test/Build Signals
- Build signals include missing addr3 DCC function pointers, DCN4.01 register fields, or DML2 arbiter type declarations.
- Runtime validation should include DCC capability for RGB, RGBE alpha, YUV420, and P010; DET/COMPBUF segment transitions; watermark pending behavior; self-refresh and USR force; and arbiter debug-bit programming.
