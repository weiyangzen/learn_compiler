# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtcoutsrc.c

## Purpose

This file is the shared rtlwifi Bluetooth coexistence adapter layer. It binds a generic `struct btc_coexist` context to `rtl_priv`, installs callback functions for register access and state queries, translates rtlwifi notifications into coexistence notification enums, and dispatches those events to hardware-specific coexistence implementations.

## Important APIs/Data Structures

- `exhalbtc_initlize_variables()` fills the `btc_coexist` callback table for MMIO, BB/RF access, H2C commands, BT register commands, debug display, get/set operations, BT MP queries, and PHYDM stubs.
- `exhalbtc_bind_bt_coex_withadapter()` binds an adapter, detects interface/chip/antenna/package/RFE details, initializes board info, and marks the coexistence context as bound.
- `halbtc_get()` and `halbtc_set()` are the generic query/mutation functions used by chip algorithms for Wi-Fi state, RSSI, firmware versions, BT flags, aggregation control, LPS control, and RA mask state.
- H2C/BT MP helpers include `halbtc_send_bt_mp_operation()`, `halbtc_set_bt_reg()`, `halbtc_get_bt_patch_version()`, and AFH/BLE/device-info query helpers.
- Dispatch functions include `exhalbtc_init_hw_config()`, `exhalbtc_init_coex_dm()`, `exhalbtc_ips_notify()`, `exhalbtc_scan_notify()`, `exhalbtc_bt_info_notify()`, `exhalbtc_periodical()`, and related event wrappers.

## Control Flow

- Variable initialization installs callbacks and initializes default BT aggregation/LPS values. Wi-Fi-only initialization instead binds a `wifi_only_cfg` and extracts Wi-Fi-only HAL data.
- Binding maps the rtlwifi bus interface to `BTC_INTF_*`, records hardware programming values, sets antenna count and position, and stores board/package/RFE metadata.
- The notification wrappers first validate that the context is bound, increment statistics, honor manual-control early exits for most events, optionally leave low power, translate rtlwifi enums to BTC enums, dispatch to the matching hardware and antenna-count implementation, then restore normal low-power handling.
- `halbtc_get()` reads current rtlwifi state such as link, scan, roam, 4-way, 5 GHz, encryption, bandwidth, RSSI, firmware version, AP count, and BT firmware/support information.
- `halbtc_set()` stores coexistence side effects in `bt_info` and triggers actions such as AMPDU aggregation reconfiguration, LPS enter/leave, low-power disable, or RA mask update.

## Dependencies

- Includes `halbt_precomp.h`, which ties together rtlwifi, chip-specific headers, and coexistence declarations.
- Uses rtlwifi core fields in `struct rtl_priv`, `rtl_mac`, `rtl_phy`, `rtl_hal`, `rtl_ps_ctl`, and helper APIs such as `rtl_read_*`, `rtl_write_*`, `rtl_set_bbreg`, `rtl_set_rfreg`, `rtl_rx_ampdu_apply`, `rtl_lps_enter`, and `rtl_lps_leave`.
- Uses kernel completion primitives for synchronous BT MP command responses.
- Dispatch depends on hardware type macros such as `IS_HARDWARE_TYPE_8821`, `IS_HARDWARE_TYPE_8723B`, and `IS_HARDWARE_TYPE_8192E`.

## Integration Points

- Called by `rtl_btc.c`, which allocates the context and exposes these functions through `struct rtl_btc_ops`.
- Dispatches to chip modules such as `halbtc8821a2ant.c`, one-antenna/other-chip coexistence implementations, and Wi-Fi-only hooks.
- Consumes BT MP response data parsed by `rtl_btc_btmpinfo_notify()` via shared `bt_info` fields and `bt_mp_comp` completion.
- Provides debug display helpers used by chip-specific coexistence info output.

## Risks

- The dispatch matrix is hardware-type and antenna-count dependent; missing or wrong branches silently skip coexistence handling.
- Several callbacks are stubs or placeholders, including some PHYDM queries and low-power helpers, so chip algorithms may receive zero/default data.
- `halbtc_aggregation_check()` uses a static timestamp shared across contexts and rate-limits aggregation reconfiguration for eight seconds.
- LPS enter/leave helpers include comments questioning whether blocking is allowed in the current context.
- BT MP query helpers depend on firmware response timing and shared completion state; timeouts can leave stale feature/version data.

## Test/Build Signals

- Build signal: the file must resolve all chip-specific `ex_btc*` functions reachable from its dispatch branches and match declarations in `halbtcoutsrc.h`.
- Runtime signal: `btc_statistics` counters should increase for bind, init, notifications, BT info, and periodical paths.
- Behavioral signal: context binding should populate chip interface, antenna count, package, RFE, and single-antenna path before hardware init.
- Failure signal: missing coexistence actions show as no BT info updates, unchanged debug counters, unchanged coex registers, broken AMPDU adjustment, or incorrect LPS control during coexistence.
