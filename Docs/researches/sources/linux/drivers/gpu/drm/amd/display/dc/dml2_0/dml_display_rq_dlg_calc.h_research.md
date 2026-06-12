# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml_display_rq_dlg_calc.h

## Purpose
This header declares the DML2.0 register extraction functions for RQ, DLG, TTU, and arbitration programming.

## Important APIs and data structures
- `dml_rq_dlg_get_rq_reg()` calculates request queue register fields.
- `dml_rq_dlg_get_dlg_reg()` calculates DLG and TTU register fields.
- `dml_rq_dlg_get_arb_params()` calculates or supplies display arbitration parameters.
- Public data structures are DML register structs from `display_mode_core_structs.h` and `display_mode_lib_defines.h`.

## Control flow
There is no executable flow in the header. Comments state that callers should run mode programming before requesting register values.

## Dependencies
It includes DML core structure and definition headers and forward-declares `struct display_mode_lib_st`.

## Integration points
`dml2_utils.c` uses these declarations when populating DC pipe contexts after full validation. Hardware programming code later consumes the fields stored in `pipe_ctx`.

## Risks
The API assumes `mode_lib` contains valid post-programming data for the requested `pipe_idx`. Calling it before DML programming or with mismatched pipe mapping can produce invalid register values.

## Test/build signals
Compile success validates the extraction interface. Runtime signals are successful per-pipe RQ/DLG/TTU register population without assertions.
