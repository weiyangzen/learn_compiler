# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn31/dcn31_hubbub.c

## Purpose
This file implements DCN3.1 Hubbub behavior, adding configurable return buffer (CRB), DET/COMPBUF programming, DCN31 watermarks including Z8 stutter watermarks, DCC capability selection, DCHUB system-context initialization, reference-clock handling, pstate verification, and constructor wiring.

## Important APIs/Data Structures
- `dcn31_init_crb`, `dcn31_program_det_size`, `dcn31_wait_for_det_apply`, and `dcn31_program_compbuf_size` manage DET segments and compressed-buffer allocation in 64 KB CRB segments.
- `hubbub31_program_urgent_watermarks`, `hubbub31_program_stutter_watermarks`, and `hubbub31_program_pstate_watermarks` update cached `hubbub2->watermarks` values and program hardware registers for sets A-D.
- `hubbub31_get_dcc_compression_cap` computes DCC controls from pixel format, swizzle support, scan direction, segment order, detile buffer size, and debug flags.
- `hubbub31_init_dchub_sys_ctx` programs framebuffer/AGP apertures and initializes VMID 0 and VMID 15 when a GART page table is present.
- `hubbub31_verify_allow_pstate_change_high` polls debug data for pstate allow and force-enables pstate allow after timeout.
- `hubbub31_funcs` binds these operations into `struct hubbub_funcs`.

## Control Flow
Construction starts with `hubbub31_construct`, which calls `hubbub3_construct`, then replaces the function table with `hubbub31_funcs` and stores detile/pixel/CRB sizes. At runtime, CRB init reads current DET and COMPBUF segment state, then programming callbacks update DET or COMPBUF registers. Watermark programming calls urgent, stutter, and pstate helpers in sequence and only lowers cached/hardware values when `safe_to_lower` permits it; otherwise it reports pending work. DCC capability first validates debug policy, pixel format, and swizzle, then derives DCC control from detile request size and scan direction.

## Dependencies
- Includes DCN30 and DCN31 Hubbub headers plus `dm_services.h` and `reg_helper.h`.
- Reuses common helpers including `hubbub2_update_dchub`, `hubbub2_init_vm_ctx`, `hubbub3_dcc_support_swizzle`, `hubbub2_dcc_support_pixel_format`, `hubbub21_wm_read_state`, `hubbub1_allow_self_refresh_control`, `hubbub2_read_state`, `hubbub3_read_reg_state`, and `dcn21_dchvm_init`.
- Uses register helper macros `REG_GET`, `REG_SET`, `REG_UPDATE`, `REG_WAIT`, `REG_WRITE`, and `REG_READ`.

## Integration Points
- Provides the DCN31 `struct hubbub_funcs` implementation used by display resource construction.
- VM aperture programming integrates with physical address configuration and VMID setup.
- DCC capability integrates with plane validation and surface programming.
- Pstate and self-refresh hooks integrate with bandwidth/watermark management.

## Risks
- `convert_and_clamp` asserts if a computed watermark exceeds the field clamp, indicating underflow risk.
- CRB assertions require DET plus COMPBUF segments to fit within `crb_size_segs`; bad sizing can trip assertions or misconfigure hardware.
- Pstate verification force-enables pstate allow on timeout to avoid hangs, which is a recovery path that may hide a deeper sequencing issue.
- The pstate watermark helper sets `wm_pending = false` in one B-state lowering branch, unlike the other states; edits should treat this carefully.

## Test/Build Signals
- Build signals include missing register fields from `HUBBUB_MASK_SH_LIST_DCN31` or changed `struct hubbub_funcs` members.
- Runtime signals include DET apply waits, COMPBUF `CONFIG_ERROR`, DCC enablement decisions, watermark pending behavior, pstate wait warnings, and self-refresh behavior under stutter debug flags.
