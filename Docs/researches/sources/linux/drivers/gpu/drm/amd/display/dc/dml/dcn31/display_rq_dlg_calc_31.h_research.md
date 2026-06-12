# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_rq_dlg_calc_31.h

## Purpose

This header declares the public DCN31 request queue, display logic generator, and TTU register calculation APIs. It is the interface used by DML consumers to convert pipe parameters and VBA-derived system state into hardware-facing RQ, DLG, and TTU register structures.

## Important APIs/data structures

- `dml31_rq_dlg_get_rq_reg(...)` fills `display_rq_regs_st` for one `display_pipe_params_st`.
- `dml31_rq_dlg_get_dlg_reg(...)` fills `display_dlg_regs_st` and `display_ttu_regs_st` for one pipe selected from a compacted `display_e2e_pipe_params_st` array.
- `struct display_mode_lib` is forward-declared because this header only needs the pointer type.
- `display_rq_regs_st`, `display_dlg_regs_st`, `display_ttu_regs_st`, `display_pipe_params_st`, and `display_e2e_pipe_params_st` come from `../display_rq_dlg_helpers.h`.

## Control flow

The header itself has no executable flow. Its comments describe the expected call flow: RQ register calculation derives request parameters and extracts register fields, while DLG calculation consumes compacted end-to-end pipe parameters plus pipe index and feature flags to compute timing and TTU values.

## Dependencies

The direct dependency is `../display_rq_dlg_helpers.h`, which provides the register and pipe parameter structures used by the prototypes. The implementation also requires the broader DML type system and math/VBA helper APIs, but those are not pulled in here except through the helper header and the forward declaration.

## Integration points

The RQ API is an entry point for programming or testing request queue register values for a single pipe. The DLG API is an entry point for per-pipe display timing register programming and depends on multi-pipe context, including `num_pipes` and `pipe_idx`, so combined configurations such as split or ODM modes can be evaluated with awareness of neighboring pipes.

## Risks

- The DLG API accepts several policy booleans (`cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, `immediate_flip_support`), but the implementation may ignore some of them; callers should not assume each flag independently changes behavior without checking the implementation.
- `pipe_idx` must identify a valid entry in the compacted pipe array; the API does not encode bounds safety in the type system.
- The register structs are output parameters and must be non-null and writable.

## Test/build signals

Compilation validates that all helper structures are visible and that DCN31 callers match the declared signatures. Runtime validation should compare generated RQ, DLG, and TTU fields against known-good DML vectors for single-plane, dual-plane, VM/HostVM, cursor, split, and ODM configurations.
