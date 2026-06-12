# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_mpc.c

## Purpose
This file implements the DCN201 multiple pipe combiner wrapper by combining DCN1/DCN2 MPC helpers with DCN201 output rate-control programming.

## Important APIs/Data Structures
The key local helpers are `mpc201_set_out_rate_control()` and `mpc201_init_mpcc()`. The exported constructor is `dcn201_mpc_construct()`, and the function table is `dcn201_mpc_funcs`. It initializes `struct dcn201_mpc` and the base `struct mpc` MPCC array.

## Control Flow
Rate-control programming updates the selected `MUX[opp_id]` to enable or disable rate control and choose 2x mode, then optionally programs flow-control mode and counts. Construction stores context and register metadata, clears the MPCC use mask, records `num_mpcc`, and initializes every MPCC slot to a disconnected default state.

## Dependencies
The implementation depends on DCN20 MPC helpers declared through `dcn201_mpc.h`, register helper macros, and shared MPC/MPCC data structures.

## Integration Points
The MPC vtable is used by plane composition/resource code. Most operations are inherited from MPC1/MPC2 helpers; DCN201 adds output rate control for DWB or output flow-control scenarios.

## Risks
`opp_id` indexes the `MUX` register array without local bounds checks. MPCC defaults encode disconnected DPP as `0xf`; code reading this must preserve that convention. Flow-control programming is optional and skipped when the pointer is null.

## Test/Build Signals
Build requires all inherited MPC helper symbols and added rate-control fields. Runtime validation should cover plane insert/remove, MPCC idle checks, denorm/CSC/gamma programming, background color, and output rate-control register writes.
