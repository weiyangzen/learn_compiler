# Research: sources/linux/drivers/net/wireless/ath/ath11k/thermal.h

## Purpose

`thermal.h` defines ath11k thermal constants, per-radio thermal state, and the public thermal lifecycle/event/throttling API with stubs for builds that cannot reach the Linux thermal framework.

## Important APIs/Data Structures

- Constants define low/high temperature marks, maximum throttle state, default duty cycle, hwmon name length, and WMI synchronization timeout.
- `struct ath11k_thermal` stores the cooling device pointer, WMI completion, cached throttle state, and latest temperature.
- Public declarations include `ath11k_thermal_register()`, `ath11k_thermal_unregister()`, `ath11k_thermal_set_throttling()`, and `ath11k_thermal_event_temperature()`.
- Stub implementations return success or do nothing when `CONFIG_THERMAL` is not reachable.

## Control Flow

The header selects real function declarations or no-op inline definitions through `IS_REACHABLE(CONFIG_THERMAL)`. The data structure documents locking expectations: `throttle_state` is protected by `conf_mutex`, while `temperature` is protected by `data_lock`.

## Dependencies

The file relies on kernel thermal types, completions, `HZ`, and ath11k core types supplied by including contexts. It is tightly coupled to firmware thermal mitigation constants consumed by `thermal.c`.

## Integration Points

`struct ath11k_thermal` is embedded in per-radio state and is used by sysfs/hwmon, thermal cooling device callbacks, WMI temperature events, and firmware mitigation command paths. The stubs allow ath11k core code to keep lifecycle calls unconditional across thermal-enabled and thermal-disabled builds.

## Risks

Disabled thermal support is silent because lifecycle and throttling calls return success without doing anything. Locking rules are only described by comments and enforced in implementation, so direct field access from new code could race unless it follows the stated mutex/spinlock split.

## Test/Build Signals

Build signals should cover reachable and unreachable `CONFIG_THERMAL` combinations. Enabled builds should expose thermal symbols and initialize completions before use. Disabled builds should compile without thermal framework linkage and avoid observable cooling or hwmon registration.
