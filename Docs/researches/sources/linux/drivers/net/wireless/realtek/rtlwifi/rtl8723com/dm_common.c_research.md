# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723com/dm_common.c

## Purpose
This file implements small dynamic-management initialization helpers shared by RTL8723AE and RTL8723BE. It initializes dynamic TX power, EDCA turbo state, and dynamic BB power-saving state.

## Important APIs/Data Structures
- `rtl8723_dm_init_dynamic_txpower` disables dynamic TX power and resets current/last high-power levels to normal.
- `rtl8723_dm_init_edca_turbo` clears EDCA turbo and related traffic-direction flags.
- `rtl8723_dm_init_dynamic_bb_powersaving` initializes `struct ps_t` CCA/RF states to max sentinel values and clears RSSI/minimum initialization fields.
- All three functions are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow
Each function is a direct initializer: obtain `rtl_priv(hw)`, then assign defaults to `rtlpriv->dm` or `rtlpriv->dm_pstable`. There are no loops, hardware accesses, or error returns.

## Dependencies
- Includes `../wifi.h`, local `dm_common.h`, and `../rtl8723ae/dm.h` for shared DM constants such as `TXHIGHPWRLEVEL_NORMAL`, `CCA_MAX`, and `RF_MAX`.
- Depends on `struct ieee80211_hw`, `struct rtl_priv`, and rtlwifi private accessors.

## Integration Points
- Called by chip-specific dynamic-management initialization code during driver startup or reset.
- Exported symbols are linked from `rtl8723-common.o` into RTL8723AE/BE modules.
- `rf.c` later reads `rtlpriv->dm.dynamic_txhighpower_lvl` while deriving TX power.

## Risks
- The helpers assume the shared `rtl_priv` DM structure layout is compatible across 8723 variants.
- Initialization order matters: later dynamic-management code expects these sentinels and flags before watchdog or power calculations run.
- Including `rtl8723ae/dm.h` for common constants creates a cross-directory dependency that can surprise RTL8723BE maintainers.

## Test/Build Signals
- Build signal: exported symbols resolve and shared constants compile.
- Runtime signal: dynamic TX power starts disabled, EDCA turbo starts off, and BB power-saving state begins from `CCA_MAX`/`RF_MAX`.
- Regression signal: unexpected initial TX power reductions or EDCA behavior after device start would point to these defaults or call ordering.
