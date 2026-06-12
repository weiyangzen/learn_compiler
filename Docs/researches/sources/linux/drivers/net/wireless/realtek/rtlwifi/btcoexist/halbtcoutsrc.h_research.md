# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtcoutsrc.h

## Purpose

This header defines the shared Bluetooth coexistence interface used by rtlwifi and chip-specific coexistence modules. It contains common constants, enums, board/BT/link/statistics structures, the `struct btc_coexist` callback table, Wi-Fi-only configuration types, and the exported `exhalbtc_*` API.

## Important APIs/Data Structures

- Common macros describe execution mode, RF path aliases, antenna paths, antenna-source types, MIMO power-save modes, Wi-Fi link bits, and RSSI-state predicates.
- Enums define chip interfaces/types, message classes, RSSI states, Wi-Fi role/frequency/bandwidth/traffic direction, power-save types, get/set operation IDs, notification types, packet types, BT MP opcodes, and BT MP request numbers.
- `struct btc_board_info` stores hardware-derived BT chip, antenna, package, RFE, and customer data.
- `struct btc_bt_info`, `struct btc_stack_info`, `struct btc_bt_link_info`, and `struct btc_statistics` hold mutable coexistence state, stack/profile state, normalized link state, and event counters.
- `struct btc_coexist` is the central context and callback table for adapter binding, board info, BT info, statistics, completion state, register operations, H2C submission, get/set callbacks, BT register operations, PHYDM hooks, and BT query helpers.
- `struct wifi_only_cfg` and `struct wifi_only_haldata` support the Wi-Fi-only path with adapter, HAL data, and interface type.

## Control Flow

- The header itself has no runtime logic, but it defines the state machine vocabulary consumed by `halbtcoutsrc.c` and chip-specific modules.
- Chip algorithms call `btc_get` and `btc_set` with `enum btc_get_type` and `enum btc_set_type` IDs instead of directly reading rtlwifi state.
- External callers enter through `exhalbtc_*` lifecycle and notification functions; those functions dispatch to chip-specific implementations based on runtime hardware and antenna count.
- Wi-Fi-only users call `exhalbtc_initlize_variables_wifi_only()` and Wi-Fi-only hardware/notification wrappers using `struct wifi_only_cfg`.

## Dependencies

- Includes `../wifi.h`, which supplies rtlwifi core structures, enums, register helpers, and kernel types.
- Requires chip-specific implementations to include this header through `halbt_precomp.h`.
- The inline `halwifionly_phy_set_bb_reg()` depends on `rtl_set_bbreg()` and a valid `wifi_only_cfg->adapter`.

## Integration Points

- `rtl_btc.c` uses `rtl_btc_coexist()` and `rtl_btc_wifi_only()` macros to access contexts stored in `rtlpriv->btcoexist`.
- `halbtcoutsrc.c` implements the declared `exhalbtc_*` functions and installs callbacks into `struct btc_coexist`.
- Chip-specific modules such as RTL8821A two-antenna code use the callback table and enums to remain mostly independent of `struct rtl_priv` internals.
- Wi-Fi-only modules use the `wifi_only_cfg` structure and inline BB setter to configure hardware without a full BT coexistence context.

## Risks

- The header is a broad cross-module contract; enum renumbering or structure layout changes can break many chip implementations.
- The `IN` and `OUT` macros are documentation-only and provide no type safety.
- `struct btc_coexist` contains many function pointers, so missing initialization can crash later chip callbacks.
- Several fields mirror rtlwifi or firmware state and can become stale if notifications are missed.
- The Wi-Fi-only inline helper performs no null checks and directly casts the adapter pointer to `struct rtl_priv`.

## Test/Build Signals

- Build signal: all modules including this header should agree on enum names, structure fields, and `exhalbtc_*` prototypes.
- Runtime signal: debug output and BT coexistence algorithms should be able to query Wi-Fi status through `btc_get` and mutate shared state through `btc_set`.
- Integration signal: `rtl_btc_get_ops_pointer()` users should be able to allocate contexts and reach the `exhalbtc_*` implementation through this contract.
