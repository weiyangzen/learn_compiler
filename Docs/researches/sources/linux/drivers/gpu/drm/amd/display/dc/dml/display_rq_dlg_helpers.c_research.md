# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/display_rq_dlg_helpers.c

## Purpose
This file implements diagnostic printer functions for DML requestor/deadline-generator structures. It formats RQ sizing, RQ DLG, RQ misc, DLG system parameters, RQ registers, DLG registers, and TTU registers through the DML logging macro.

## Important APIs/Data Structures
- `print__rq_params_st()` prints the combined `_vcs_dpi_display_rq_params_st`, including luma and chroma sizing, DLG, and misc subsections.
- `print__data_rq_sizing_params_st()` prints chunk, minimum chunk, metadata chunk, MPTE group, and DPTE group sizes.
- `print__data_rq_dlg_params_st()` prints swath, request-per-swath, meta PTE, DPTE row/group, and meta row/chunk derived parameters.
- `print__data_rq_misc_params_st()` prints swath byte totals and 256-byte block geometry.
- `print__dlg_sys_params_st()` prints watermark and bandwidth system inputs for DLG timing.
- `print__data_rq_regs_st()` and `print__rq_regs_st()` print encoded RQ register fields and expansion modes.
- `print__dlg_regs_st()` prints many DLG register fields, including reference-cycle timing, prefetch ratios, PTE/meta delivery, line delivery, cursor/XFC, and dynamic metadata registers.
- `print__ttu_regs_st()` prints TTU QoS watermarks and request-delivery registers.

## Control Flow
The file has no computation beyond formatting:
1. Higher-level DML code calls a printer with a `mode_lib` and a pointer to the structure being inspected.
2. The printer emits section headers and field/value pairs via `dml_print()`.
3. Composite printers delegate to more specific luma/chroma or register subsection printers.

## Dependencies
- Includes `display_rq_dlg_helpers.h` for prototypes and structure declarations through `display_mode_lib.h`.
- Includes `dml_logger.h` for `dml_print()`.
- Requires `mode_lib->logger` to be valid because `dml_print()` expands to `DC_LOG_DML()`.

## Integration Points
- Called from `dml1_display_rq_dlg_calc.c` when calculating and extracting RQ/DLG/TTU values.
- Provides observability for debugging DML register programming and timing calculations.
- Its field list must stay aligned with the `_vcs_dpi_display_*` structures defined outside this file.

## Risks
- These functions can generate large logs when called in hot paths or for many pipes.
- Format strings assume integer or floating type widths that match the current structure field types. Type changes can cause misleading logs or compiler warnings.
- The functions do not guard null pointers; callers must pass valid `mode_lib` and structure pointers.
- Several `(void)` casts suppress unused warnings but the structures are still dereferenced later in most functions; they should not be read as null-safety guards.

## Test/Build Signals
- Compilation validates that all printed field names still exist.
- Runtime debug logs are the primary signal. A representative RQ/DLG calculation should show all sections without format warnings or crashes.
- No standalone functional tests are present; changes should be checked with DML debug logging enabled.
