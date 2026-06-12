# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_rq_dlg_calc_21.h

## Purpose
This header exposes the DCN 2.1 RQ, DLG, and TTU calculation entry points implemented in `display_rq_dlg_calc_21.c`. It is the small public contract that lets the rest of the display stack request hardware register values from the DCN 2.1 DML calculation code.

## Important APIs/Data Structures
- `dml21_rq_dlg_get_rq_reg()` calculates and fills `display_rq_regs_st` for one pipe.
- `dml21_rq_dlg_get_dlg_reg()` calculates and fills `display_dlg_regs_st` and `display_ttu_regs_st` for one pipe within a compacted end-to-end pipe array.
- Inputs include `struct display_mode_lib`, `display_pipe_params_st`, `display_e2e_pipe_params_st`, pipe count, pipe index, and policy booleans for cstate, pstate, VM, viewport position, and immediate flip behavior.
- The header relies on type definitions from `dm_services.h` and `display_rq_dlg_helpers.h`.

## Control Flow
- The header has no runtime control flow. It declares the functions consumed by DCN 2.1 resource and bandwidth code.
- Callers first use `dml21_rq_dlg_get_rq_reg()` when they need only request queue register fields.
- Callers use `dml21_rq_dlg_get_dlg_reg()` when full timing, prefetch, TTU, and QoS register fields are required for a selected pipe.

## Dependencies
- Includes `dm_services.h` for common display/core types and service macros.
- Includes `../display_rq_dlg_helpers.h` for the register and pipe parameter structures named in the prototypes.
- Forward declares `struct display_mode_lib` so consumers do not need the full DML implementation header from this file alone.

## Integration Points
- This is the include boundary between DCN 2.1 display programming code and the DML register-calculation implementation.
- The output structs from these functions are intended for lower-level register programming paths that configure RQ, DLG, and TTU hardware blocks.
- The boolean arguments preserve compatibility with callers that choose whether to account for cstate, pstate, VM, viewport position, and immediate flip features.

## Risks
- Prototype changes have broad impact because callers depend on exact output struct ownership and input constness.
- Some booleans are ignored in the current implementation, so callers could assume policy control that the DCN 2.1 calculation does not actually apply.
- The header does not enforce that `pipe_idx` is within `num_pipes`; callers must provide a valid compacted pipe array.

## Test/Build Signals
- Build signal: any mismatch between this header and `display_rq_dlg_calc_21.c` should surface as compile or link errors.
- Integration signal: successful DCN 2.1 display mode validation and register programming should be able to include this header and call both declared APIs.
- Runtime signal: valid RQ/DLG/TTU register dumps from the implementation confirm the header contract is wired to the correct calculation code.
