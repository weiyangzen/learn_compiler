# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_init.c

## Purpose

This file constructs the DCN32 hardware sequencer by assigning DCN32-specific and inherited function implementations into the public `dc->hwss` callback table and the private `dc->hwseq->funcs` table.

## Important APIs and Data Structures

- `static const struct hw_sequencer_funcs dcn32_funcs` defines the public hardware sequencer surface for initialization, stream enable/disable, plane programming, bandwidth, cursor, writeback, link output, SubVP, MALL, topology, and update handling.
- `static const struct hwseq_private_funcs dcn32_private_funcs` defines lower-level sequencing helpers for pipe init, MPCC update, transfer functions, power down, blanking, stream timing, power gating, ODM, DSC, MALL, and backend reset.
- `dcn32_hw_sequencer_init_functions(struct dc *dc)` copies those tables into `dc->hwss` and `dc->hwseq->funcs`.

## Control Flow

Construction is direct: the caller invokes `dcn32_hw_sequencer_init_functions()`, which assigns the two static tables. The tables mix callbacks implemented in `dcn32_hwseq.c` with inherited DCN10/DCN20/DCN21/DCN30/DCN31/DCE110 helpers.

Notable DCN32-specific public callbacks include `init_hw`, `unblank_stream`, `interdependent_update_lock`, `prepare_bandwidth`, `apply_idle_power_optimizations`, `disable_link_output`, SubVP/phantom-stream functions, `update_dsc_pg`, topology transition checks, pixel-rate divider calculation, and outstanding update programming.

Notable private callbacks include DCN32 transfer functions, power gating of plane/HUBP/DSC, `init_blank`, MALL pipe configuration, force-pstate and MALL selection updates, ODM update, DCCG K1/K2 calculation, FIFO resync, and backend reset.

## Dependencies

The file includes hardware sequencer headers for DCE110, DCN10, DCN20, DCN21, DCN30, DCN31, DCN32, and DCN401. It depends on those versions exposing compatible function signatures for the shared callback tables.

## Integration Points

- Called by DCN32 resource or device construction code to activate the DCN32 sequencer.
- Bridges generic Display Core operations to version-specific implementations in `dcn32_hwseq.c`.
- Makes DCN32 behavior available to higher-level commit, mode-set, bandwidth, link, cursor, and power-management paths through `dc->hwss`.

## Risks

- A wrong table entry can route a DCN32 operation through an older helper that lacks DCN32-specific sequencing requirements.
- NULL callbacks such as `apply_ctx_for_surface` and `does_plane_fit_in_mall` must be tolerated by callers.
- This file has broad behavioral impact because a single callback assignment controls every runtime use of that operation.
- Inherited callbacks must remain ABI-compatible with the shared table fields and DCN32 resource objects.

## Test and Build Signals

- Build should catch missing prototypes and incompatible callback signatures.
- Runtime validation should cover DCN32 mode set, boot init, DP/eDP link operations, SubVP, MALL/CAB idle optimization, DSC/ODM, writeback, cursor, and power gating.
- A useful inspection signal is that `dc->hwss` and `dc->hwseq->funcs` contain non-NULL entries for every operation expected by DCN32 commit paths.
