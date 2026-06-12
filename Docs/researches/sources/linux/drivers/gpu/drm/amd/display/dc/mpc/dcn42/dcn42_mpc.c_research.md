# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn42/dcn42_mpc.c

## Purpose

This file implements DCN4.2 MPC behavior, primarily adding RMCM-specific shaper and 3DLUT fast-load controls while reusing DCN401 and DCN3.2 MCM functionality for the standard MPC hooks. It also updates MPCC initialization and blending for wider global alpha/gain fields.

## Important APIs/Data Structures

- `mpc42_init_mpcc` initializes MPCC defaults with 12-bit `global_alpha` and `global_gain` values.
- `mpc42_update_blending` writes blending mode fields plus `MPCC_CONTROL2` global alpha/gain.
- RMCM shaper APIs include `mpc42_power_on_rmcm_shaper_3dlut`, `mpc42_configure_rmcm_shaper_lut`, RAM A/B settings helpers, `mpc42_program_rmcm_shaper_lut`, and `mpc42_populate_rmcm_lut`.
- RMCM fast-load/3DLUT APIs include `mpc42_enable_3dlut_fl`, `mpc42_update_3dlut_fast_load_select`, `mpc42_program_rmcm_lut_read_write_control`, `mpc42_program_rmcm_3dlut_size`, `mpc42_program_rmcm_3dlut_fast_load_bias_scale`, `mpc42_program_rmcm_bit_depth`, and `mpc42_set_fl_config`.
- `mpc42_read_mpcc_state` extends base MPCC state reads with RMCM register snapshots.
- `dcn42_mpc_funcs` exposes both inherited MPC hooks and a nested `.rmcm` function table for RMCM-specific operations.

## Control Flow

Construction assigns `dcn42_mpc_funcs`, stores register metadata, clears state, records counts, and initializes every MPCC with `mpc42_init_mpcc`. Standard MPC operations mostly flow through inherited DCN3/DCN32/DCN401 callbacks, while RMCM operations are reached through the `.rmcm` subtable. RMCM shaper programming powers memory, selects RAM A/B, writes region settings and packed PWL entries, then optionally powers memory down. Fast-load configuration disconnects the fast-load source, programs write mask, bit depth, RAM bank, bias/scale, LUT size/mode, reconnects the requested HUBP, and toggles RMCM connection.

## Dependencies

The file includes `reg_helper.h`, `dc.h`, `dcn42_mpc.h`, `dcn10/dcn10_cm_common.h`, `basics/conversion.h`, and `mpc.h`. It relies on DCN42 register fields from `dcn42_mpc.h`, inherited DCN401 functions such as `mpc401_set_gamut_remap` and `mpc401_populate_lut`, DCN3.2 functions such as `mpc32_program_shaper` and `mpc32_program_3dlut`, and DCN3/DCN2/ DCN1 helpers for common plane, mux, denorm, CSC, and state operations.

## Integration Points

`dcn42_mpc_construct` is the resource-construction entry for DCN4.2 MPC objects. The generic MPC interface uses the top-level `dcn42_mpc_funcs` callbacks for normal display pipeline operations. New RMCM functionality is isolated under `dcn42_mpc_funcs.rmcm`, allowing callers that understand RMCM to configure fast-loaded RMCM 3DLUT/shaper state without replacing the older MCM callbacks.

## Risks

There are two parallel color-management paths: inherited MCM functions and new RMCM functions. Callers must select the correct function-table slot for the target hardware block. `mpc42_read_mpcc_state` only reads RMCM details when `mpcc_inst < 2`, so additional instances would need explicit support. Several fast-load helpers hard-code connection values such as `0` and disconnected value `0xF`. Power and fast-load sequencing is hardware-sensitive; wrong order can cause underflow, stale LUT contents, or debugger breaks on memory status checks.

## Test/Build Signals

Build success requires DCN42 register tables and `struct mpc_funcs` RMCM members to match these callbacks. Runtime validation should cover 12-bit blending defaults, RMCM shaper LUT programming, RMCM 3DLUT fast-load enable/select/status, LUT size selection for `CM_LUT_SIZE_333333` and `CM_LUT_SIZE_171717`, bias/scale programming, bit-depth switching, and MPCC state dumps. Regression coverage should confirm inherited DCN401/DCN32 hooks still work through the DCN42 function table.
