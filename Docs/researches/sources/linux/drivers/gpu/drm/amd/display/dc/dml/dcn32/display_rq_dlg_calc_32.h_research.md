# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_rq_dlg_calc_32.h

## Purpose
This header declares the DCN32 request queue and DLG/TTU register generation entry points. It is the public contract used by the DML dispatch layer to call the DCN32 register-packing implementation.

## Important APIs/data structures
The header forward declares `struct display_mode_lib` and exposes:

- `dml32_rq_dlg_get_rq_reg(display_rq_regs_st *rq_regs, struct display_mode_lib *mode_lib, const display_e2e_pipe_params_st *e2e_pipe_param, unsigned int num_pipes, unsigned int pipe_idx)`.
- `dml32_rq_dlg_get_dlg_reg(struct display_mode_lib *mode_lib, display_dlg_regs_st *dlg_regs, display_ttu_regs_st *ttu_regs, display_e2e_pipe_params_st *e2e_pipe_param, unsigned int num_pipes, unsigned int pipe_idx)`.

The data structures come from `display_rq_dlg_helpers.h` and ultimately `display_mode_structs.h`: `display_rq_regs_st`, `display_dlg_regs_st`, `display_ttu_regs_st`, and `display_e2e_pipe_params_st`.

## Control flow
The header has no executable flow. Its comments identify `dml32_rq_dlg_get_rq_reg` as the main test/debug entry point for RQ register field values and `dml32_rq_dlg_get_dlg_reg` as the entry point for DLG and TTU values from system settings.

## Dependencies
It includes `../display_rq_dlg_helpers.h`, which supplies shared RQ/DLG register types and print/helper declarations. The function signatures also depend on the DML library object and pipe parameter contract.

## Integration points
`display_mode_lib.c` includes this header and binds the two declarations into the DCN32 function table. The implementation in `display_rq_dlg_calc_32.c` must match these prototypes exactly.

## Risks
Because this header is the ABI-like boundary between the DML dispatcher and DCN32 implementation, parameter order mistakes or const mismatches can break dispatch at compile time. The v2 suffix is absent from the symbol names but present in `struct dml_funcs`, so maintainers must not confuse these signatures with older DCN request/DLG callbacks that include explicit cstate/pstate/vm/immediate-flip booleans.

## Test/build signals
Builds that compile `display_mode_lib.c` and `display_rq_dlg_calc_32.c` verify the prototype/function-table match. Functional validation depends on DCN32 mode programming paths that request RQ, DLG, and TTU registers through DML.
