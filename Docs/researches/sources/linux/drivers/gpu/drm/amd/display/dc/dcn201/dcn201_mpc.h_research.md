# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_mpc.h

## Purpose
This header defines the DCN201 MPC register descriptor surface and wrapper structure, extending DCN2 MPC with output rate-control and flow-control fields.

## Important APIs/Data Structures
Macros include `TO_DCN201_MPC`, `MPC_REG_LIST_DCN201`, `MPC_OUT_MUX_REG_LIST_DCN201`, `MPC_COMMON_MASK_SH_LIST_DCN201`, and `MPC_REG_FIELD_LIST_DCN201`. Structures are `dcn201_mpc_registers`, `dcn201_mpc_shift`, `dcn201_mpc_mask`, and `dcn201_mpc`. The constructor is `dcn201_mpc_construct()`.

## Control Flow
No executable control flow is present. The macros expand DCN2 register lists and append DCN201-specific fields for resource table initialization.

## Dependencies
It includes `dcn20/dcn20_mpc.h` and depends on DCN2 MPC macros and generic MPC types being available.

## Integration Points
`dcn201_mpc.c` consumes the added fields to implement `set_out_rate_control`. Resource construction uses this header to create tables compatible with the DCN201 MPC function table.

## Risks
Because most register lists alias DCN2 definitions, any DCN201 hardware divergence not represented here would be missed. Added fields must correspond to `MPC_OUT0_MUX` masks and apply consistently to all mux instances.

## Test/Build Signals
Compilation of table initializers and `dcn201_mpc.c` validates the register surface. Runtime tests should verify output mux rate control and inherited MPC behavior.
