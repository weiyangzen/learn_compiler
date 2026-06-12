# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8822bwifionly.c

## Purpose

This file contains the RTL8822B Wi-Fi-only hardware configuration helpers. It configures PTA/antenna-related baseband registers for systems where Bluetooth coexistence is not active and switches the antenna path based on 2.4 GHz versus 5 GHz operation.

## Important APIs/Data Structures

- `ex_hal8822b_wifi_only_hw_config()` writes a fixed sequence of BB register settings for Wi-Fi-only control, antenna mux selection, grant debug signals, and GNT_WL/GNT_BT defaults.
- `ex_hal8822b_wifi_only_scannotify()` and `ex_hal8822b_wifi_only_switchbandnotify()` are event hooks that forward the current band to the antenna switch helper.
- `hal8822b_wifi_only_switch_antenna()` writes register `0xcbc[9:8]` to select the 5 GHz or 2.4 GHz antenna path.
- `struct wifi_only_cfg` is the only state passed in; this file relies on its adapter pointer through the inline `halwifionly_phy_set_bb_reg()` helper.

## Control Flow

- Initialization programs BB control at `0x4c`, software control at `0xcb4`, antenna mux at `0x974`, additional control registers `0x1990`, `0xcbc`, `0x70`, `0x1704`, and `0x1700`.
- Scan and band-switch notifications do not maintain local state; both immediately call `hal8822b_wifi_only_switch_antenna()` with the supplied `is_5g` value.
- The antenna switch uses `0x1` for 5 GHz and `0x2` for non-5 GHz in the selected bit field.

## Dependencies

- Includes `halbt_precomp.h`, which provides `struct wifi_only_cfg` and the inline BB register setter.
- Depends on `rtl_set_bbreg()` through `halwifionly_phy_set_bb_reg()`.
- The file assumes the caller has initialized `wifionlycfg->adapter` before any register writes.

## Integration Points

- Intended to be called by the shared Wi-Fi-only coexistence wrappers declared in `halbtcoutsrc.h`.
- The public functions are declared in `halbtc8822bwifionly.h`.
- Events originate from rtlwifi BT-coexist wrapper functions such as Wi-Fi-only hardware init, scan notify, and band-switch notify.

## Risks

- Register constants are hardware-specific magic values. Mistakes can leave GNT_BT asserted, misroute the antenna, or break 2.4/5 GHz switching.
- There is no null check for `wifionlycfg` or its adapter pointer, so callers must guarantee valid initialization.
- The file has no explicit hardware-type guard; dispatch must ensure these helpers are only used for RTL8822B Wi-Fi-only configurations.

## Test/Build Signals

- Build signal: the functions must compile with the declarations in `halbtc8822bwifionly.h` and with `struct wifi_only_cfg` visible from `halbtcoutsrc.h`.
- Runtime signal: BB register traces should show the expected initialization writes and `0xcbc` updates on scan or band switch.
- Behavioral signal: Wi-Fi-only RTL8822B devices should retain correct antenna selection when moving between 2.4 GHz and 5 GHz.
