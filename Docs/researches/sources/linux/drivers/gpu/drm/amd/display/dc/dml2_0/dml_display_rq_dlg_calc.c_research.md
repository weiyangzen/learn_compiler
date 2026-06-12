# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml_display_rq_dlg_calc.c

## Purpose
This file converts DML mode-programming results into hardware-facing request queue, display logic generator, TTU, and arbitration parameter structures. It is the register extraction layer used after `dml_mode_programming()`.

## Important APIs and data structures
- `dml_rq_dlg_get_rq_reg()` fills `dml_display_rq_regs_st` for a DML pipe.
- `dml_rq_dlg_get_dlg_reg()` fills `dml_display_dlg_regs_st` and `dml_display_ttu_regs_st`.
- `dml_rq_dlg_get_arb_params()` fills `dml_display_arb_params_st` with static arbitration defaults.
- Internal `is_dual_plane()` classifies YUV420 and RGBE-alpha formats as dual-plane.
- The functions rely on `struct display_mode_lib_st` and many `dml_get_*` accessors.

## Control flow
RQ extraction resolves the plane index, source format, tiling mode, chunk sizes, group sizes, swath heights, DET size, linear PTE row height, and phantom-pipe state. It encodes log2-based register fields and computes chroma plane DET base allocation differently for phantom and dual-plane surfaces.

DLG/TTU extraction resolves timing, plane, hardware resource, cursor, ODM mode, pixel/ref clock ratio, prefetch metrics, VM/PTE/meta row timing, line/request delivery timing, and QoS watermarks. It handles ODM bypass versus 2:1/4:1 combine positioning, converts floating-point DML timing into fixed-point register fields, clamps several oversized fields, and asserts many hardware range requirements.

## Dependencies
The file includes `dml_display_rq_dlg_calc.h`, `display_mode_core.h`, and `display_mode_util.h`. It depends on DML math/log helpers, DML getters, debug print macros, and register structure definitions.

## Integration points
`dml2_calculate_rq_and_dlg_params()` calls these APIs per mapped DC pipe, then `dml2_update_pipe_ctx_dchub_regs()` copies the results into `pipe_ctx`. The calculations assume mode support and mode programming have already populated `mode_lib->ms.cache_display_cfg` and mode-program outputs.

## Risks
- Many values are asserted against register ranges rather than gracefully handled.
- `ref_freq_to_pix_freq` must be below 4.0 and both ref/pixel clocks must be nonzero.
- The ODM combine logic assumes DML pipe indices for the same plane are contiguous.
- Dual-plane DET split uses ratio heuristics and a special phantom half-MB split that must match hardware expectations.

## Test/build signals
Build success validates DML getter and register struct compatibility. Runtime signals include no range assertions during validation, sensible RQ/DLG/TTU register dumps when debug logging is enabled, and correct scanout behavior for scaled, dual-plane, cursor, ODM, and phantom-pipe cases.
