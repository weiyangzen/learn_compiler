# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_hwseq.h

## Purpose

This header declares the DCN35 hardware sequencer API surface for initialization, power management, root-clock control, pipe operations, timing control, cursor offload, and link output handling.

## Important APIs and Data Structures

- Initialization and boot: `dcn35_init_hw()`, `dcn35_power_down_on_boot()`, `dcn35_z10_restore()`, and `dcn35_init_pipes()`.
- Root-clock and HPO controls: `dcn35_dpp_root_clock_control()`, `dcn35_dpstream_root_clock_control()`, `dcn35_physymclk_root_clock_control()`, `dcn35_setup_hpo_hw_control()`, and `dcn35_set_dmu_fgcg()`.
- Plane and pipe controls: `dcn35_enable_plane()`, `dcn35_plane_atomic_disable()`, and `dcn35_disable_plane()`.
- Power gating sequence declarations: `dcn35_calc_blocks_to_gate()`, `dcn35_calc_blocks_to_ungate()`, `dcn35_hw_block_power_up()`, `dcn35_hw_block_power_down()`, and `dcn35_root_clock_control()`.
- Bandwidth and timing: `dcn35_prepare_bandwidth()`, `dcn35_optimize_bandwidth()`, `dcn35_set_drr()`, `dcn35_set_static_screen_control()`, `dcn35_set_long_vblank()`, and `dcn35_is_dp_dig_pixel_rate_div_policy()`.
- Cursor offload: abort, begin, commit, pipe update, DRR notification, and immediate programming helpers.
- Link output: `dcn35_disable_link_output()`.

## Control Flow

The header does not execute logic. It allows init files to wire the DCN35 implementation into callback tables and lets DCN351 include/reuse DCN35 behavior while overriding selected operations.

## Dependencies

It includes `hw_sequencer_private.h`, which supplies `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct pg_block_update`, `struct dce_hwseq`, link resource types, and timing parameter structures used in declarations.

## Integration Points

- `dcn35_init.c` consumes most declarations for callback table construction.
- `dcn351_init.c` includes this header to reuse DCN35 functions in DCN351 tables.
- `dcn351_hwseq.c` calls DCN35 block-selection helpers before applying DCN351-specific contiguous gating rules.

## Risks

- Duplicate declarations for `dcn35_dsc_pg_control()` and `dcn35_disable_link_output()` should remain identical; divergent duplicates would create compile failures.
- Some declared symbols are not implemented in the inspected `dcn35_hwseq.c` subset, so build integration depends on either omitted source outside this subset or stale declarations being unused.
- Header changes affect both DCN35 and DCN351 construction because the latter reuses many DCN35 callbacks.

## Test and Build Signals

- Compile-time checking is the key signal: unresolved symbols, incompatible callback signatures, or duplicate declaration mismatches should be caught by the driver build.
- Runtime validation is indirect through DCN35/DCN351 callback use in hardware initialization, bandwidth transitions, PG/RCG transitions, cursor offload, and link disable.
