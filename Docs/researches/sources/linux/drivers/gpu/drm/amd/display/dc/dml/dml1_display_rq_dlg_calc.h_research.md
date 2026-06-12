# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dml1_display_rq_dlg_calc.h

## Purpose
This header declares the DCN1 DML RQ/DLG calculation API. It separates register-definition-agnostic RQ parameter calculation, RQ register extraction, and DLG/TTU timing register calculation.

## Important APIs/Data Structures
- `dml1_extract_rq_regs()` converts `_vcs_dpi_display_rq_params_st` into `_vcs_dpi_display_rq_regs_st`.
- `dml1_rq_dlg_get_rq_params()` computes requestor parameters from `_vcs_dpi_display_pipe_source_params_st`.
- `dml1_rq_dlg_get_dlg_params()` computes `_vcs_dpi_display_dlg_regs_st` and `_vcs_dpi_display_ttu_regs_st` from RQ/DLG params, DLG system params, e2e pipe params, and enable flags for C-state, P-state, VM, and immediate flip.

## Control Flow
The intended call sequence is:
1. Call `dml1_rq_dlg_get_rq_params()` for a pipe source.
2. Call `dml1_extract_rq_regs()` if encoded RQ registers are needed.
3. Call `dml1_rq_dlg_get_dlg_params()` to produce DLG and TTU registers for the same pipe/timing context.

## Dependencies
- Forward-declares `struct display_mode_lib`.
- Includes `display_rq_dlg_helpers.h`, which in turn includes `display_mode_lib.h` and makes the `_vcs_dpi_display_*` types visible.
- Uses `bool`, so it relies on the included DML/kernel headers for boolean type availability.

## Integration Points
- Included by DML code that needs DCN1 RQ/DLG register calculation.
- Its API is tightly coupled to the e2e pipe, RQ, DLG system, DLG register, and TTU register structures defined in the DML display-mode library.
- The comments document that `dml1_rq_dlg_get_rq_params()` is intended to produce real values independent of register encoding.

## Risks
- API callers must supply consistent RQ/DLG parameters and e2e pipe parameters; the header does not enforce that the same source/timing was used.
- Misordered calls can encode stale or uninitialized structures.
- The exported functions mutate output structures by pointer and assume valid storage.

## Test/Build Signals
- Build success verifies the declarations match implementation and visible structure definitions.
- Functional verification should compare generated RQ/DLG/TTU registers with known DCN1 DML vectors for representative pipe formats and timing modes.
