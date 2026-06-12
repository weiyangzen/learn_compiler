# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_hwseq.c

## Purpose

This file implements DCN 3.5 hardware sequencer behavior. It builds on older DCN sequencing while adding DCN35-specific initialization, root-clock control, power-gating block selection, bandwidth-time gating/ungating, pipe reset, DRR/static-screen handling, cursor offload coordination with DMUB, and updated link-disable behavior.

## Important APIs and Data Structures

- `dcn35_init_hw()` performs hardware bring-up, including clock init, BIOS golden init, DCCG init, reference clock derivation, link encoder init, DP blanking, hubbub init, pipe init, audio/panel/ABM init, DIO memory power, HPO HW control, clock gating, watermark notification, p-state controls, request limits, DMUB capability query, and PG status initialization.
- `dcn35_init_pipes()` resets or preserves display pipes, DET size, MPC muxing, TG state, HUBP/DPP state, OPP tree state, plane disconnect, and DSC PG state.
- `dcn35_calc_blocks_to_gate()` and `dcn35_calc_blocks_to_ungate()` fill `struct pg_block_update` based on current/new pipe resources, HPO stream usage, DSC/HUBP/DPP/MPCC/OPP/OPTC/DPSTREAM/PHYSYMCLK use, eDP presence, and sequential ONO constraints.
- `dcn35_hw_block_power_down()`, `dcn35_hw_block_power_up()`, and `dcn35_root_clock_control()` apply the computed power and root-clock updates using `pg_cntl`, `dccg`, and private sequencer root-clock callbacks.
- `dcn35_prepare_bandwidth()` powers up and enables clocks before calling `dcn20_prepare_bandwidth()`. `dcn35_optimize_bandwidth()` calls `dcn20_optimize_bandwidth()` then powers down and disables clocks.
- `dcn35_update_odm()` configures ODM combine/bypass, disables MPC output rate control for involved OPPs, clocks ODM OPPs, and updates DSC.
- Plane helpers include `dcn35_enable_plane()`, `dcn35_plane_atomic_disable()`, and `dcn35_disable_plane()`.
- Timing helpers include `dcn35_set_drr()`, `dcn35_set_static_screen_control()`, `dcn35_set_long_vblank()`, and `dcn35_is_dp_dig_pixel_rate_div_policy()`.
- Cursor offload helpers operate on DMUB shared `cursor_offload_v1` payloads and mark HUBP/DPP cursor-offload state while staging pipe register snapshots.

## Control Flow

Initialization logs PG state, initializes clocks and DCCG, optionally invokes BIOS golden init, computes reference clocks, initializes only physical link encoders, blanks DP displays, initializes hubbub, then resets pipes unless seamless boot rules preserve active pipes. It follows with audio, panel, ABM, DIO, HPO, clock-gating, memory-low-power, watermark, p-state, CRB, request-limit, DMUB capability, and PG status setup.

Pipe init first blanks/locks enabled TGs, clears DET programming, resets MPC instances, resets HUBP/DPP/OPP/TG state, disconnects MPCC, disables planes, reinitializes ODM/TG, cleans stale MPC trees, then powers down unused DSC blocks while preserving any DSC still attached to a running OPTC.

Bandwidth preparation computes resources that must be ungated for the target context, enables root clocks, powers up required domains, and then invokes the inherited DCN20 bandwidth preparation. Optimization performs the inverse after bandwidth optimization.

Power-down order handles HPO first when requested, then either regular HUBP/DPP then DSC ordering or sequential ONO descending DSC/HUBP-DPP ordering, followed by plane/OTG domain control. Power-up enables plane/OTG first, powers DSC and HUBP/DPP in the required order, then powers HPO.

Cursor offload flow begins by choosing the OTG master stream index and next payload slot, clears the pipe mask, records staged HUBP/DPP state, and commits by updating shared last-write and finish indices. Abort emits a blank begin/commit pair so firmware skips stale payloads.

## Dependencies

This file depends on DC core state/resource types, DCCG, DCHUBBUB, HUBP, DPP, OPP, MPC, DSC, timing generator, link services, link encoder config, VPG, I2C, DMUB outbox/shared state, and inherited DCN10/DCN20/DCN30/DCN31 helper APIs. It uses `pg_cntl` function tables for domain power control and `dccg` function tables for root-clock and DSC clock gating.

## Integration Points

- `dcn35_init.c` installs these functions into public and private hardware sequencer tables.
- `dcn351_init.c` reuses many DCN35 functions and overrides selected power-gating callbacks with DCN351-specific variants.
- DMUB firmware integrates through idle power optimization, cursor offload, low-power state, and capability query paths.
- Resource pool construction must provide `pg_cntl`, DCCG, hubbub, pipe resources, timing generators, DSCs, HPO stream encoders, link encoders, and debug/caps fields used by the gating algorithms.

## Risks

- `pg_block_update` indexing assumes resource instances fit within pipe/resource array bounds; mismatched resource counts can corrupt gating decisions.
- Sequential ONO logic intentionally broadens HUBP/DPP gating requirements when DSC and HUBP instances differ; changes can violate hardware power-order constraints.
- Power and root-clock order matters. Disabling clocks before gating or enabling power before clocks can break register access.
- `dcn35_init_pipes()` mutates `dc->current_state` pipe contexts during reset; incorrect preservation logic can disrupt seamless boot or active pipes.
- Cursor offload writes volatile DMUB shared memory and depends on write-index protocol; off-by-one or missing pipe mask updates can cause firmware to program stale cursor data.
- `should_avoid_empty_tu()` relies on link rate and timing calculations for tunneled DP; unsupported rates assert and disable the divider policy.
- The file contains prototypes in the header for functions such as `dcn35_dsc_pg_control()` and `dcn35_enable_power_gating_plane()` that are not implemented in this file in the inspected subset, so symbol provenance must be verified during build.

## Test and Build Signals

- Build should verify all declared callbacks resolve and match `hw_sequencer_funcs` and `hwseq_private_funcs` signatures.
- Runtime signals include successful DCN35 boot/resume, stable PG debug logs, no power-gating timeouts, correct HPO and DSC behavior, no blanking regressions under seamless boot, and no underflow after pipe init.
- Scenario coverage should include eDP PSR/replay idle optimization, external-display blocking of idle optimization, DP tunneling with low TU occupancy, DSC with ODM, HPO DP, root-clock optimization flags, cursor offload begin/update/commit/abort, DRR/static-screen triggers, long vblank, and headless boot power down.
