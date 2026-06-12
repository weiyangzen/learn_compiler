# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn201/dcn201_resource.h

## Purpose

This header declares the public DCN 2.0.1 resource-pool entry point and the minimal wrapper type needed by the generic resource framework. It also defines DP PHY power-state constants used around DCN201 link handling.

## Important APIs/Data Structures

- `RRDPCS_PHY_DP_TX_PSTATE_POWER_UP`, `RRDPCS_PHY_DP_TX_PSTATE_HOLD`, `RRDPCS_PHY_DP_TX_PSTATE_HOLD_OFF`, and `RRDPCS_PHY_DP_TX_PSTATE_POWER_DOWN` name DP transmitter PHY power states.
- `TO_DCN201_RES_POOL(pool)` converts a generic `struct resource_pool *` into `struct dcn201_resource_pool *`.
- `struct dcn201_resource_pool` embeds `struct resource_pool base` without adding DCN201-specific fields.
- `dcn201_create_resource_pool()` is the sole exported constructor for this resource implementation.

## Control Flow

- Higher-level DC initialization includes this header, calls `dcn201_create_resource_pool()`, and then treats the returned value as a generic `struct resource_pool`.
- Destruction is not exposed directly; it is reached through the `destroy` callback installed in the resource pool by `dcn201_resource.c`.
- The power-state constants are available to DCN201 code paths that need named values for transmitter programming.

## Dependencies

- Includes `core_types.h`, which supplies `struct dc`, `struct resource_pool`, `struct dc_init_data`, and related Display Core declarations.
- Forward declares `struct _vcs_dpi_display_pipe_params_st`, matching the pattern used by nearby DCN resource headers even though this header only exports the constructor.
- Depends on the generic resource framework through the embedded `struct resource_pool`.

## Integration Points

- This header is the contract between ASIC selection code and the DCN201 resource-pool implementation.
- `TO_DCN201_RES_POOL` is used by the C file's destroy path to recover the concrete allocation from the generic base pointer.
- The DP PHY power-state defines align link-resource code with hardware register encodings without exposing register headers to every caller.

## Risks

- The wrapper struct has no private fields, so any future DCN201-only state must be added carefully without breaking container conversions.
- The power-state constants are raw hardware values; incorrect reuse outside the intended DP TX P-state context could program invalid fields.
- Since only the constructor is declared, external callers should not assume access to DCN201 internals; adding exported helpers would widen coupling.

## Test/Build Signals

- Build signal: including this header should be sufficient for ASIC initialization code to call `dcn201_create_resource_pool()`.
- Link signal: the constructor prototype must match the definition in `dcn201_resource.c`.
- Runtime signal: the returned `resource_pool` should destroy cleanly through its callback, proving `TO_DCN201_RES_POOL` matches the allocation layout.
