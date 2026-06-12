# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723com/dm_common.h

## Purpose
This header declares the shared RTL8723 dynamic-management initialization helpers implemented in `dm_common.c`.

## Important APIs/Data Structures
- `rtl8723_dm_init_dynamic_txpower`
- `rtl8723_dm_init_edca_turbo`
- `rtl8723_dm_init_dynamic_bb_powersaving`
- Each API takes `struct ieee80211_hw *hw` and mutates rtlwifi private dynamic-management state.

## Control Flow
The header itself has no flow. Including modules call these functions during DM or hardware initialization before watchdog and runtime adjustment logic is active.

## Dependencies
- Requires the including translation unit to have `struct ieee80211_hw` declared.
- Implementations depend on rtlwifi private structures and shared RTL8723 DM constants.

## Integration Points
- Included by RTL8723BE `sw.c` and other chip-specific modules that need common DM setup.
- Functions are exported from the `rtl8723-common` object built by the common Makefile.

## Risks
- The header does not document required call order relative to chip-specific DM initialization.
- Prototype drift from `dm_common.c` would cause build failures.

## Test/Build Signals
- Build signal: chip-specific modules compile and link against the exported common functions.
- Runtime signal: no direct output; correct startup DM defaults are observed through later power and EDCA behavior.
