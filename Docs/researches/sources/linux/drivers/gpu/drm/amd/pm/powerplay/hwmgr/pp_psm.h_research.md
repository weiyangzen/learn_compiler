# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_psm.h

## Purpose

`pp_psm.h` declares the Power State Management API used by the AMD PowerPlay hardware manager. It exposes lifecycle, state-selection, and dynamic adjustment functions implemented in `pp_psm.c`.

## Important APIs/Data Structures

- Includes `hwmgr.h`, making `struct pp_hwmgr`, `struct pp_power_state`, `enum PP_StateUILabel`, and related PowerPlay definitions available to function prototypes.
- Public API:
  - `psm_init_power_state_table(struct pp_hwmgr *hwmgr)`
  - `psm_fini_power_state_table(struct pp_hwmgr *hwmgr)`
  - `psm_set_boot_states(struct pp_hwmgr *hwmgr)`
  - `psm_set_performance_states(struct pp_hwmgr *hwmgr)`
  - `psm_set_user_performance_state(struct pp_hwmgr *hwmgr, enum PP_StateUILabel label_id, struct pp_power_state **state)`
  - `psm_adjust_power_state_dynamic(struct pp_hwmgr *hwmgr, bool skip_display_settings, struct pp_power_state *new_ps)`

## Control Flow

The header has no executable flow. It defines an include guard, imports the hardware manager definitions, and declares the PSM functions for use by other PowerPlay modules.

## Dependencies

- Depends on `hwmgr.h` for all major types in the prototypes.
- Depends on the Linux/kernel type environment transitively for `bool`.
- Paired directly with `pp_psm.c`; callers rely on the return conventions implemented there.

## Integration Points

This header is the narrow public contract for the PSM implementation. Hardware manager initialization code can allocate/free the power-state table through the lifecycle functions, policy code can request boot/performance/user states, and runtime paths can call `psm_adjust_power_state_dynamic()` to reconcile display, SMC, DPM, and workload policy.

## Risks

- The prototypes do not document ownership of `struct pp_power_state **state` returned by `psm_set_user_performance_state()`; implementation returns an internal table pointer.
- The API does not indicate that PSM may be unsupported and still return success when `hwmgr->ps` is absent.
- `psm_adjust_power_state_dynamic()` accepts an optional `new_ps`, but the header does not describe how it interacts with `hwmgr->request_ps`.

## Test/Build Signals

- Any compile unit including this header should see consistent `hwmgr.h` definitions.
- Link-time errors will expose missing `pp_psm.c` symbols if this header is used without the implementation.
- API tests should validate caller expectations around success returns when PSM is unsupported and around internal pointer lifetime for selected user states.
