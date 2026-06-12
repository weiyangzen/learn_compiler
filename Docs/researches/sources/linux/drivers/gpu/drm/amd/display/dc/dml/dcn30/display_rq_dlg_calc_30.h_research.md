# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_rq_dlg_calc_30.h

## Purpose
This header exposes the DCN 3.0 RQ/DLG calculation entry points. It gives other display-mode code access to request-queue register calculation and DLG/TTU timing register calculation without exposing the large helper implementation in the `.c` file.

## Important APIs/Data Structures
- `dml30_rq_dlg_get_rq_reg()` calculates `display_rq_regs_st` from a `display_pipe_params_st`.
- `dml30_rq_dlg_get_dlg_reg()` calculates `display_dlg_regs_st` and `display_ttu_regs_st` from compacted `display_e2e_pipe_params_st` arrays plus enable flags for cstate, pstate, VM, viewport position handling, and immediate flip.
- The header forward-declares `struct display_mode_lib` and imports the DML request/DLG helper types through `../display_rq_dlg_helpers.h`.

## Control Flow
The header has no runtime control flow. It establishes the external contract used by callers: allocate output register structs, pass a populated DML mode library and pipe description, and receive computed register-field values.

## Dependencies
- Depends on `display_rq_dlg_helpers.h` for register and pipe helper structures.
- Depends on callers already having concrete definitions for `display_mode_lib`, pipe parameter structs, and boolean support from the surrounding kernel/DML include graph.

## Integration Points
- This file is the compile-time bridge between DCN 3.0 DML calculation code and consumers in the AMD display driver.
- The comments document the intended test-facing entry point for RQ register extraction and the system-facing entry point for DLG/TTU calculation.
- The `dml30_` prefix distinguishes these routines from neighboring DCN revisions.

## Risks
- Because `display_mode_lib` is only forward-declared, consumers must include the appropriate full DML headers before dereferencing or allocating that type.
- The second API has many related flags; mismatched caller semantics for cstate, pstate, VM, viewport ignoring, or immediate flip can change timing results without type-system help.
- The header exposes only declarations, so ABI compatibility relies on the implementation preserving parameter ordering exactly.

## Test/Build Signals
- Header integration is validated by compiling callers that include this file and link against `display_rq_dlg_calc_30.c`.
- API-level tests should verify that outputs are zero-initialized by the implementation and populated deterministically for known pipe inputs.
- Build failures around unknown `display_*_st` types usually indicate missing or reordered inclusion of `display_rq_dlg_helpers.h` and DML base headers.
