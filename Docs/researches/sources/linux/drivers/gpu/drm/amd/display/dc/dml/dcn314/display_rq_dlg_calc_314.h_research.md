# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_rq_dlg_calc_314.h

## Purpose
This header is the public DCN 3.1.4 interface for converting DML pipe inputs into request queue, display logic generator, and time-to-use register structures. It provides the two externally callable register-calculation hooks implemented in `display_rq_dlg_calc_314.c`.

## Important APIs/Data Structures
- Include guard: `__DML314_DISPLAY_RQ_DLG_CALC_H__`.
- Includes `../display_rq_dlg_helpers.h`, which supplies `display_rq_regs_st`, `display_dlg_regs_st`, `display_ttu_regs_st`, `display_pipe_params_st`, and `display_e2e_pipe_params_st`.
- `dml314_rq_dlg_get_rq_reg()` calculates RQ register fields for one pipe source configuration.
- `dml314_rq_dlg_get_dlg_reg()` calculates DLG and TTU register fields for one pipe inside a compacted end-to-end pipe array.
- Inputs include a DML context, the selected pipe index, number of active pipes, and policy flags for C-state, P-state, VM, viewport-position handling, and immediate flip support.

## Control Flow
The header itself has no runtime logic. The intended call flow is: prepare DML pipe parameters, call `dml314_rq_dlg_get_rq_reg()` for request queue programming, and call `dml314_rq_dlg_get_dlg_reg()` after mode validation has populated timing, scaling, clock, watermark, and VBA-derived values needed for DLG/TTU programming.

## Dependencies
- Depends directly on `display_rq_dlg_helpers.h` for register and pipe structures.
- Forward-declares `struct display_mode_lib`; callers still need the full DML definition wherever they allocate or mutate the object.
- Semantically depends on helper functions and VBA getters used by the implementation to obtain watermarks, prefetch timing, VM/PTE service timing, and calculated clock values.

## Integration Points
- Used by DCN 3.1.4 DML dispatch to program generation-specific RQ/DLG/TTU calculations.
- RQ output feeds hardware request queue fields such as chunk sizes, meta/PTE group sizes, swath heights, expansion modes, and detile-buffer plane split.
- DLG/TTU output feeds timing, prefetch, VM/PTE/meta, cursor, and QoS register programming for a selected pipe.
- The compacted `display_e2e_pipe_params_st` array ties this interface to bandwidth validation and pipe-population code that maps DC pipes to DML pipe indices.

## Risks
- The API trusts callers to provide a valid `pipe_idx` within `num_pipes`; invalid indexing would corrupt calculations in the implementation.
- The boolean policy flags are part of the ABI even though some are ignored in the current implementation; future changes can alter behavior without a signature change.
- Structure definitions come from a shared helper header, so incompatible helper changes affect all generation-specific RQ/DLG calculators.
- The implementation writes hardware-format fixed-point fields; callers must ensure DML validation has already constrained timing and clock inputs to legal ranges.

## Test/Build Signals
- Build signal: this header must compile with the shared helper types and link to `dml314_rq_dlg_get_rq_reg()` and `dml314_rq_dlg_get_dlg_reg()`.
- Runtime signal: representative DCN 3.1.4 modes should produce populated RQ, DLG, and TTU structures without assertion failures in the implementation.
- Useful coverage includes single-plane RGB, dual-plane YUV/RGBE alpha, linear and tiled surfaces, vertical scan, ODM combine, VM, immediate flip, cursor, and interlaced timing cases.
