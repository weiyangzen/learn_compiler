# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_psm.c

## Purpose

`pp_psm.c` implements Power State Management for the AMD PowerPlay hardware manager. It builds the in-memory power-state table from ASIC-specific callbacks, selects requested states by classification or UI label, applies state transition rules, and updates DPM/profile settings.

## Important APIs/Data Structures

- `struct pp_hwmgr`: central context used throughout the file. This code reads and writes fields such as `ps`, `num_ps`, `ps_size`, `boot_ps`, `uvd_ps`, `request_ps`, `current_ps`, `not_vf`, `request_dpm_level`, `dpm_level`, `workload_mask`, `workload_setting`, and `power_profile_mode`.
- `struct pp_power_state`: table element copied into request/current state buffers. The file uses `classification.flags`, `classification.ui_label`, `id`, and `hardware`.
- `hwmgr->hwmgr_func`: supplies ASIC-specific callbacks including `get_num_of_pp_table_entries`, `get_power_state_size`, `get_pp_table_entry`, and optionally `set_power_profile_mode`.
- Public functions:
  - `psm_init_power_state_table()`
  - `psm_fini_power_state_table()`
  - `psm_set_boot_states()`
  - `psm_set_performance_states()`
  - `psm_set_user_performance_state()`
  - `psm_adjust_power_state_dynamic()`

## Control Flow

Initialization checks whether required callbacks exist. If either table-size callback is absent, it treats PSM as unsupported and returns success. Otherwise it computes each power-state record size as the ASIC-specific hardware state size plus `sizeof(struct pp_power_state)`, allocates the state table plus separate request/current buffers, and fills each entry through `get_pp_table_entry()`. Boot and UVD states are remembered by classification flags, and boot state contents are copied into current/request buffers.

Selection helpers walk the variable-sized `hwmgr->ps` array with pointer arithmetic based on `hwmgr->ps_size`. `psm_set_boot_states()` selects the state with `PP_StateClassificationFlag_Boot`. `psm_set_performance_states()` selects the UI performance state. `psm_set_user_performance_state()` returns a pointer to the first state with the requested UI label and falls back from Battery/Balanced to Performance if needed.

Dynamic adjustment first handles non-VF display and power-state work. It optionally notifies display configuration changes, runs `power_state_management()` if the power-state table exists, or applies clock-adjust rules for ASICs without PSM support. It then notifies SMC display configuration after adjustment. Afterward it tries to force the requested DPM level, updates `hwmgr->dpm_level` on success, and applies workload-derived power profile mode unless DPM is forced to manual.

`power_state_management()` applies state adjustment rules, compares current and requested hardware state, checks whether display configuration requires an SMC update, and calls `phm_set_power_state()` when a transition is required.

## Dependencies

- Includes `pp_psm.h`, which includes `hwmgr.h`.
- Uses kernel allocation helpers `kcalloc`, `kzalloc`, and `kfree`.
- Uses `pr_warn`, `memcpy`, `fls`, and Linux error codes.
- Depends on PHM helper functions referenced through included headers: `phm_apply_state_adjust_rules`, `phm_check_states_equal`, `phm_check_smc_update_required_for_display_configuration`, `phm_set_power_state`, `phm_display_configuration_changed`, `phm_notify_smc_display_config_after_ps_adjustment`, `phm_apply_clock_adjust_rules`, and `phm_force_dpm_levels`.

## Integration Points

This file bridges generic PowerPlay state-management flow with ASIC-specific table providers in `hwmgr->hwmgr_func`. It also coordinates with display configuration handling and SMC/DPM control through PHM helper calls. The public functions declared in `pp_psm.h` are the main entry points used by the hardware manager lifecycle and runtime policy changes.

## Risks

- Several public functions assume a valid `hwmgr` pointer; only `psm_fini_power_state_table()` explicitly checks for null.
- `psm_init_power_state_table()` sets `num_ps` and `ps_size` before all allocations succeed; on allocation failure, some scalar fields may remain set even though buffers are freed or null.
- Pointer arithmetic over `hwmgr->ps` relies on `ps_size` matching the actual allocated stride and on callback-filled entries respecting that layout.
- `psm_set_user_performance_state()` resets `*state` only before the first search. When falling back to Performance after Battery/Balanced, it jumps to `restart_search` without resetting `*state` to the table base, so the fallback search starts at the end of the table.
- `power_state_management()` copies `hwmgr->request_ps` into `current_ps` even when `new_ps` was supplied as the requested state, which may desynchronize `current_ps` from the actual transition target.
- Missing boot classification leaves `current_ps`/`request_ps` zero-initialized while initialization still succeeds.

## Test/Build Signals

- Build should catch missing declarations for PHM helper functions and `struct pp_hwmgr` fields.
- Allocation failure tests should verify cleanup of `ps`, `request_ps`, and `current_ps`.
- Table initialization tests should cover unsupported callback cases, invalid table entries, boot/UVD classification detection, and variable-size state strides.
- Runtime tests should cover DPM level forcing, workload mask selection, non-manual profile updates, and display notification sequencing with `skip_display_settings` both true and false.
