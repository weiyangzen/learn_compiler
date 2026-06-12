# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/display_rq_dlg_helpers.h

## Purpose
This header declares the diagnostic printer API for requestor, deadline-generator, and TTU data structures used by the DML RQ/DLG calculation path.

## Important APIs/Data Structures
- Declares `print__rq_params_st()` for combined RQ parameters.
- Declares luma/chroma data printers for `_vcs_dpi_display_data_rq_sizing_params_st`, `_vcs_dpi_display_data_rq_dlg_params_st`, and `_vcs_dpi_display_data_rq_misc_params_st`.
- Declares `print__dlg_sys_params_st()` for DLG system-level timing and bandwidth inputs.
- Declares register dump helpers for `_vcs_dpi_display_data_rq_regs_st`, `_vcs_dpi_display_rq_regs_st`, `_vcs_dpi_display_dlg_regs_st`, and `_vcs_dpi_display_ttu_regs_st`.

## Control Flow
The header has no executable control flow. It allows RQ/DLG calculation code to call debug dump helpers after deriving parameters or encoded registers.

## Dependencies
- Includes `display_mode_lib.h`, which provides `struct display_mode_lib` and all `_vcs_dpi_display_*` structure definitions used by the prototypes.
- The implementation depends on `dml_logger.h`, but the header itself exposes only printer signatures.

## Integration Points
- Included by `dml1_display_rq_dlg_calc.h`, making the printer declarations available to the RQ/DLG calculator and its consumers.
- Tightly coupled to the names and shapes of DML display RQ/DLG structs from `display_mode_lib.h`.
- Used for debug instrumentation rather than functional calculation.

## Risks
- Including `display_mode_lib.h` from this header can increase compile coupling.
- Any rename or layout change to the `_vcs_dpi_display_*` types must be reflected in both this header and its implementation.
- The printer functions require valid pointers and a logger-bearing `mode_lib`; the API does not encode nullability.

## Test/Build Signals
- Successful compilation of `display_rq_dlg_helpers.c` and `dml1_display_rq_dlg_calc.c` confirms signature/type alignment.
- Debug-log runs through RQ/DLG calculation are the practical runtime signal.
