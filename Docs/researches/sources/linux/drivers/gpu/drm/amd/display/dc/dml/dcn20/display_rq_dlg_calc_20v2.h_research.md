# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20v2.h

## Purpose

This header declares the public DCN 2.0v2 Display Mode Library functions for request queue, display logic generator, and time-to-use register calculation. It lets other display code request RQ register fields for a single pipe source or DLG/TTU register fields for one pipe in a multi-pipe configuration without exposing the calculation internals.

## Important APIs/Data Structures

- `struct display_mode_lib` is forward declared and passed into both APIs to provide IP/SOC configuration, helper state, and diagnostic context.
- `dml20v2_rq_dlg_get_rq_reg()` fills `display_rq_regs_st` from one `display_pipe_params_st`.
- `dml20v2_rq_dlg_get_dlg_reg()` fills `display_dlg_regs_st` and `display_ttu_regs_st` from a compacted `display_e2e_pipe_params_st` array and a target pipe index.
- `display_rq_regs_st`, `display_dlg_regs_st`, `display_ttu_regs_st`, `display_pipe_params_st`, and `display_e2e_pipe_params_st` come from `display_rq_dlg_helpers.h` and related DML headers included by it.
- Boolean controls include `cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, and `immediate_flip_support`, matching the versioned implementation signature even where some controls may be ignored internally.

## Control Flow

The header itself has no executable control flow. It defines the call boundary used by clients:

`dml20v2_rq_dlg_get_rq_reg()` is the narrow path for RQ programming. A caller supplies mode library state, output register storage, and one pipe; the implementation computes request sizing, swath geometry, PTE/meta groups, detile buffer split, and register encodings.

`dml20v2_rq_dlg_get_dlg_reg()` is the deadline path. A caller supplies all active pipes plus the index to program; the implementation computes shared system watermark inputs, target-pipe request parameters, DLG prefetch/active deadlines, and TTU/QoS values.

## Dependencies

- Includes `../display_rq_dlg_helpers.h`, which provides the concrete structure typedefs used in the prototypes.
- Depends on the DML display type universe for pipe source, destination, output, clock, scaler, and register structures, though those are intentionally hidden behind helper headers.
- Pairs directly with `display_rq_dlg_calc_20v2.c`, which provides the declared definitions.

## Integration Points

- Used by AMD display/DCN 2.0v2 code paths that need to translate validated mode parameters into hardware-facing register structures.
- Provides a versioned alternative to the non-v2 DCN 2.0 interface, allowing callers to select the calculation model appropriate to their ASIC or DML revision.
- The pipe-array interface integrates with multi-pipe/route mode evaluation, where shared bandwidth and watermark calculations affect per-pipe DLG/TTU output.
- The output structures integrate with later register programming stages rather than directly writing hardware.

## Risks

- The v2 header is nearly identical to the non-v2 DCN 2.0 header except for symbol names, so wrong-version inclusion can compile while producing semantically wrong register calculations.
- The raw pointer and index API assumes valid inputs; the header does not enforce null checks, array bounds, or structure initialization.
- The comments mention behavior for tests and legacy timing cases, but the exact semantics are owned by the implementation, especially for cstate/pstate and ignored or version-specific toggles.
- Structure layout changes in `display_rq_dlg_helpers.h` can affect all users of this interface without this header changing.

## Test/Build Signals

- Build signal: including this header should succeed with `display_rq_dlg_helpers.h` available and should not require the full implementation header stack beyond the declared types.
- Link signal: objects using this header require definitions for `dml20v2_rq_dlg_get_rq_reg()` and `dml20v2_rq_dlg_get_dlg_reg()`.
- Versioning signal: DCN 2.0v2 tests should call these `dml20v2_*` symbols rather than the base `dml20_*` symbols.
- Behavioral signal: validation should compare the populated RQ, DLG, and TTU register structures against golden mode vectors for the DCN 2.0v2 calculation path.
