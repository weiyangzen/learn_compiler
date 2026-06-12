# Research: sources/linux/drivers/net/wireless/ath/ath5k/sysfs.c

## Purpose
This file exposes ath5k Adaptive Noise Immunity (ANI) tuning and limit values through a sysfs `ani` attribute group on the device kobject.

## Important APIs/Data Structures
- `SIMPLE_SHOW_STORE()` generates read/write sysfs attributes backed by an ANI getter expression and setter function.
- `SIMPLE_SHOW()` generates read-only sysfs attributes.
- Read/write attributes include `ani_mode`, `noise_immunity_level`, `spur_level`, `firstep_level`, `ofdm_weak_signal_detection`, and `cck_weak_signal_detection`.
- Read-only attributes include `noise_immunity_level_max`, `spur_level_max`, and `firstep_level_max`.
- `ath5k_sysfs_register()` creates the ANI attribute group.
- `ath5k_sysfs_unregister()` removes the ANI attribute group.

## Control Flow
At device setup, `ath5k_sysfs_register()` calls `sysfs_create_group()` for `ath5k_attribute_group_ani`. Generated show handlers recover `struct ieee80211_hw` from driver data, then read `hw->priv` as `struct ath5k_hw` and emit the current value. Generated store handlers parse decimal input with `kstrtoint()` and call the associated ANI setter. Teardown calls `sysfs_remove_group()`.

## Dependencies
The file depends on Linux device/sysfs APIs, `sysfs_emit()`, integer parsing, the ath5k hardware private state, ANI state fields, ANI setter functions, and ANI limit macros. It includes `reg.h` but the exposed behavior is through ANI helpers and state.

## Integration Points
- Registered and unregistered from the ath5k device lifecycle.
- Provides runtime tuning hooks for ANI behavior without debugfs.
- Setter functions feed into the ANI implementation, affecting PHY noise immunity and weak-signal detection behavior.
- Uses the device's existing `dev_get_drvdata()` link to `ieee80211_hw`.

## Risks
- Store handlers do not clamp inputs locally; validation is delegated to ANI setter functions.
- Sysfs writes can change radio behavior live, so locking and hardware state assumptions in ANI setters matter.
- The generated macro hides repeated control flow, making future per-attribute differences easy to miss.
- If device driver data is unavailable or not an `ieee80211_hw`, show/store handlers would dereference invalid state.

## Test/Build Signals
- Build coverage requires ANI functions and macros to be visible.
- Runtime signals include creation of `/sys/.../ani/` attributes, successful readback of current values, valid write behavior for tunables, rejection of malformed input, and clean group removal on device unload.
