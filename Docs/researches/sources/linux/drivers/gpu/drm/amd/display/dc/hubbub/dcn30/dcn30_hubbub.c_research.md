# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn30/dcn30_hubbub.c

## Purpose
Implements the DCN3.0 hubbub backend. It reuses DCN2/2.1 VM and watermark infrastructure while adding DCN3 DCC swizzle/capability rules, pstate force controls, watermark propagation/init helpers, and DET/compbuf register state readback.

## Important APIs and Data Structures
- `hubbub3_init_dchub_sys_ctx()` programs DCN VM apertures and VMID 0 system context.
- `hubbub3_program_watermarks()` uses DCN2.1 watermark helpers and DCN3 arbitration/self-refresh policy.
- `hubbub3_dcc_support_swizzle()` adds broader render swizzle support.
- `hubbub3_get_dcc_compression_cap()` fills newer DCC control flags in addition to block sizes.
- `hubbub3_force_wm_propagate_to_pipes()` rewrites watermark A to force propagation.
- `hubbub3_force_pstate_change_control()` forces pstate allow/deny fields.
- `hubbub3_init_watermarks()` copies set A watermark registers to sets B-D.
- `hubbub3_read_reg_state()` reads DET and compbuf control registers.

## Control Flow
System context init programs aperture registers and optional VMID 0 GART setup, returning 16 VMIDs. Watermark programming delegates to DCN2.1 urgent/stutter/pstate helpers, sets request thresholds, and only updates self-refresh control when safe to lower or stutter is disabled. DCC capability follows the detile request-size decision tree and fills DCN3-specific `dcc_controls` flags.

## Dependencies
The file depends on Display Core services, register helpers, `dcn30_hubbub.h`, DCN2 VMID setup, DCN2.1 watermark helpers, DCN1 self-refresh/pstate verification, and DCC/watermark/register-state structures.

## Integration Points
DCN3 resource construction calls `hubbub3_construct()` to install `hubbub30_funcs`. Bandwidth code uses watermark and force controls; DCC planning uses compression caps; diagnostics use hubbub state and register-state readback.

## Risks
Self-refresh control is intentionally not updated on every watermark call, which places importance on caller sequencing. DCC behavior depends on detile buffer size initialized to 184 KiB. The function table reuses DCN2.1 watermark code, including any quirks present there.

## Test and Build Signals
Runtime signals include successful DCN3 system aperture/VMID setup, DCC caps for render/display/standard swizzles, stable pstate force handling, DET/compbuf state readback, and correct watermark propagation after init or forced updates.
