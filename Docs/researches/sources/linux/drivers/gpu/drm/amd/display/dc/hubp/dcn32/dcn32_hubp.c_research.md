# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn32/dcn32_hubp.c

## Purpose
This source implements DCN 3.2 HUBP behavior on top of the DCN31/DCN3 base. Its distinguishing features are UCLK p-state force controls, MALL selection and cursor caching policy, SubVP buffering support, phantom HUBP post-enable handling, and DCN32 cursor attribute programming.

## Important APIs/Data Structures
Exports include `hubp32_update_force_pstate_disallow`, `hubp32_update_force_cursor_pstate_disallow`, `hubp32_update_mall_sel`, `hubp32_prepare_subvp_buffering`, `hubp32_phantom_hubp_post_enable`, `hubp32_cursor_set_attributes`, `hubp32_init`, and `hubp32_construct`. `dcn32_hubp_funcs` maps the common `struct hubp_funcs` interface to these functions plus inherited `hubp2_*`, `hubp3_*`, and `hubp31_*` helpers.

## Control Flow
The p-state functions update `UCLK_PSTATE_FORCE` enable/value fields for data or cursor. MALL selection writes `USE_MALL_SEL` and `USE_MALL_FOR_CURSOR`. SubVP buffering toggles `FORCE_ONE_ROW_FOR_FRAME` and aligns cursor request mode with prefetch timing. Phantom post-enable disables GSL, blanks the HUBP, and waits for no outstanding requests if the register read indicates the block is powered. Cursor attribute programming computes pitch, lines per chunk, rounded width, byte size, and whether cursor data should use MALL, then programs cursor registers and mirrors state into software caches.

## Dependencies
It depends on `dm_services.h`, `dce_calcs.h`, `reg_helper.h`, `basics/conversion.h`, and `dcn32_hubp.h`. It reuses helpers such as `hubp1_get_cursor_pitch`, `hubp2_get_lines_per_chunk`, `hubp3_program_surface_config`, `hubp31_set_unbounded_requesting`, and `hubp31_soft_reset`.

## Integration Points
Resource construction calls `hubp32_construct` to install `dcn32_hubp_funcs`. DCN401/DCN42 reuse several functions, especially cursor attributes, phantom post-enable, and SubVP buffering. The MALL and p-state hooks integrate with display power-management and SubVP flows.

## Risks
Cursor MALL selection depends on a hard threshold of 16384 bytes and rounded cursor width. Incorrect size math can choose the wrong memory path. `hubp32_init` writes `HUBPREQ_DEBUG_DB` and TTU disable state directly, so sequencing matters. Phantom post-enable includes a conditional wait that intentionally avoids timeout when power gated; misuse could hide real outstanding-request issues.

## Test/Build Signals
Build must expose DCN32-only fields in `UCLK_PSTATE_FORCE`, `DCHUBP_MALL_CONFIG`, and `DCHUBP_VMPG_CONFIG`. Runtime signals include stable cursor programming across formats, correct SubVP behavior, no p-state transition hangs, successful phantom pipe enable, and correct MALL/cache selection.
