# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20.h

## Purpose

This header declares the DCN 2.0 Display Mode Library entry points for computing request queue (RQ), display logic generator (DLG), and time-to-use (TTU) register programming. It is an interface-only file: implementation details live in the corresponding DCN 2.0 calculation source, while this header exposes the stable calls used by display mode validation, programming, and tests.

## Important APIs/Data Structures

- `struct display_mode_lib` is forward declared and supplies SoC/IP configuration, helper state, and diagnostic printing context to the calculation functions.
- `display_rq_regs_st` is the output container for request queue register fields such as chunk sizing, swath height, PTE row height, expansion mode, and plane base offsets.
- `display_dlg_regs_st` and `display_ttu_regs_st` are output containers for DLG timing and TTU/QoS register fields.
- `display_pipe_params_st` describes a single pipe source configuration used by `dml20_rq_dlg_get_rq_reg()`.
- `display_e2e_pipe_params_st` is the compacted end-to-end pipe array used by `dml20_rq_dlg_get_dlg_reg()` to compute timing in a multi-pipe display configuration.
- `dml20_rq_dlg_get_rq_reg()` is the public RQ calculation entry point for one pipe.
- `dml20_rq_dlg_get_dlg_reg()` is the public DLG/TTU calculation entry point for one pipe within an active pipe set.

## Control Flow

`dml20_rq_dlg_get_rq_reg()` receives a `display_mode_lib`, an output `display_rq_regs_st`, and one pipe description. The implementation is expected to derive register-agnostic RQ parameters from the pipe source, then encode them into the hardware-facing register structure.

`dml20_rq_dlg_get_dlg_reg()` receives the active pipe array, pipe count, target pipe index, and policy booleans controlling cstate, pstate, virtual memory, viewport position handling, and immediate flip support. The implementation computes shared system timing and per-pipe request metadata, then fills DLG and TTU output structures for the selected pipe.

## Dependencies

- Includes `../display_rq_dlg_helpers.h`, which provides the register and parameter structure definitions used in the prototypes.
- Depends on the broader DML type system through the forward-declared `struct display_mode_lib` and the helper header's display pipe/register structs.
- The header itself does not include the full display mode library implementation, avoiding unnecessary coupling for consumers that only need declarations.

## Integration Points

- Included by DCN 2.0 DML users that need to invoke RQ/DLG/TTU register calculations.
- The functions bridge high-level pipe configuration into low-level register payloads consumed by AMD display hardware programming paths.
- The `cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, and `immediate_flip_support` arguments are integration knobs from policy/mode validation into the timing calculation layer.

## Risks

- The prototypes expose many pointer outputs and raw pipe indices; callers must pass valid storage, a valid `pipe_idx`, and a matching `num_pipes` or the implementation can read invalid pipe data.
- The header does not document ownership or nullability beyond comments, so misuse is caught only by implementation assertions or downstream failures.
- Since the register structures are defined elsewhere, ABI-like compatibility depends on `display_rq_dlg_helpers.h` staying consistent with the implementation that fills those structures.
- This DCN 2.0 interface is very similar to the DCN 2.0v2 header, making accidental inclusion of the wrong version a realistic integration risk.

## Test/Build Signals

- Build signal: this header must compile wherever DCN 2.0 RQ/DLG calculations are referenced, with `display_rq_dlg_helpers.h` providing all typedefs used in the prototypes.
- Link signal: consumers including this header require matching definitions of `dml20_rq_dlg_get_rq_reg()` and `dml20_rq_dlg_get_dlg_reg()`.
- Behavioral signal: tests should compare generated `display_rq_regs_st`, `display_dlg_regs_st`, and `display_ttu_regs_st` values against known DCN 2.0 timing/register vectors.
- Negative signal: wrong pipe counts, wrong pipe index selection, or version mismatches would usually appear as assertion failures, invalid register encodings, or display bring-up/timing failures rather than header-level compile errors.
