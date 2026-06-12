# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/debug.h

## Purpose
`debug.h` defines rtlwifi debug levels, component masks, legacy debug flags, logging macros, and debugfs lifecycle prototypes. It centralizes conditional debug support around `CONFIG_RTLWIFI_DEBUG`.

## Important APIs/Data Structures
- Debug levels include `DBG_WARNING`, `DBG_DMESG`, `DBG_LOUD`, and `DBG_TRACE`.
- Component masks such as `COMP_ERR`, `COMP_INIT`, `COMP_RECV`, `COMP_SEND`, `COMP_POWER`, `COMP_EFUSE`, `COMP_REGD`, `COMP_BT_COEXIST`, and `COMP_TX_REPORT` gate log output.
- Legacy debug flag groups include EEPROM/EFUSE, init, PHY, and dynamic mechanism bits.
- `rtl_dbg`, `RTPRINT`, and `RT_PRINT_DATA` map to real functions under debug builds and inline no-ops otherwise.
- Debugfs lifecycle functions are declared as real prototypes or no-op macros.

## Control Flow
The header controls compile-time flow. With debug enabled, calls compile into function invocations that check module debug mask and level. Without debug enabled, calls compile away through static inline empty functions or empty macros.

## Dependencies
The file assumes kernel `BIT()` and `BIT_ULL()` macros and references `struct rtl_priv`, `struct ieee80211_hw`, and debugfs-related types indirectly through users.

## Integration Points
- All listed rtlwifi sources call `rtl_dbg()` or `RTPRINT()` with component masks from this header.
- `debug.c` implements the enabled-mode functions and debugfs lifecycle.
- Module parameters in `rtlpriv->cfg->mod_params` provide runtime debug mask and level filtering.

## Risks
- Duplicate `DM_PWDB` definition exists, though with the same value.
- Disabled-debug builds remove side effects in debug arguments only if arguments themselves have no required side effects; callers should not rely on debug macro evaluation.
- Component masks are shared across many driver areas, so changing a bit can alter debug visibility globally.

## Test/Build Signals
- A non-debug build should compile with all debug calls optimized away.
- A debug build should export `_rtl_dbg_print()` and `_rtl_dbg_print_data()` from `debug.c` and create debugfs helpers.
