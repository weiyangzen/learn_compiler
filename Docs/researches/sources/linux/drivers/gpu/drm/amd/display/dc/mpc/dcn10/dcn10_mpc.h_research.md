# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn10/dcn10_mpc.h

## Purpose
Defines DCN1.0 MPC register tables, field mappings, object structure, cast helper, and public helper declarations for MPCC composition.

## Important APIs/Data Structures
- `TO_DCN10_MPC()` casts a base `struct mpc` to `struct dcn10_mpc`.
- Register macros: `MPC_COMMON_REG_LIST_DCN1_0`, `MPC_OUT_MUX_COMMON_REG_LIST_DCN1_0`, and `MPC_COMMON_REG_VARIABLE_LIST`.
- Field macros: `MPC_COMMON_MASK_SH_LIST_DCN1_0` and `MPC_REG_FIELD_LIST`.
- `struct dcn_mpc_registers`, `struct dcn_mpc_shift`, `struct dcn_mpc_mask`, and `struct dcn10_mpc`.
- Declarations for construction, MPCC insertion/removal, initialization, state reads, cursor lock, and mux query.

## Control Flow
The header contains no runtime logic. Its macros generate register-table layouts and its declarations expose the DCN1.0 MPC implementation functions.

## Dependencies
- Includes `mpc.h` for common MPC, MPCC, tree, and function-table types.
- Depends on register-generation macros such as `SRII()`, `VUPDATE_SRII()`, and `SF()`.

## Integration Points
- Included by DCN10 MPC implementation and inherited by later MPC generation headers/implementations.
- Provides the structure layout expected by resource construction when creating MPC instances.

## Risks
- Register and field macro ordering must match generated tables and hardware layout.
- Later generations that reuse DCN10 helpers must preserve compatible base fields.
- `mpcc_in_use_mask` is an `int`, so the number of MPCCs must remain within its bit capacity.

## Test/Build Signals
- Compile-time macro expansion and structure initialization are the main signals.
- Runtime validation is plane composition and MPC mux programming on DCN1.0-compatible hardware.
