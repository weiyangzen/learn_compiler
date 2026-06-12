# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/rtl_btc.c

## Purpose

This file is the rtlwifi-facing Bluetooth coexistence wrapper. It allocates and frees coexistence contexts, exposes a `struct rtl_btc_ops` table to the rest of the driver, forwards lifecycle and notification events to the shared coexistence layer, parses BT MP C2H responses, and provides small query helpers for LPS, AMPDU, EDCA, and BT state.

## Important APIs/Data Structures

- `rtl_btc_operation` maps the public `rtl_btc_*` functions into the operation table returned by `rtl_btc_get_ops_pointer()`.
- `rtl_btc_init_variables()` and `rtl_btc_init_variables_wifi_only()` allocate `struct btc_coexist` or `struct wifi_only_cfg` contexts and call the matching shared initialization functions.
- `rtl_btc_*_notify()` functions forward IPS, LPS, scan, connect, media status, periodic, halt, BT-info, special-packet, and band-switch events.
- `rtl_btc_btmpinfo_notify()` parses extended BT firmware response C2H payloads and completes `bt_mp_comp`.
- Query helpers expose `bt_info` fields such as LPS/RPWM, BT-controlled LPS, limited DIG, BT disabled, and AMPDU aggregation controls.

## Control Flow

- During init, the file allocates a context with `kzalloc_obj`, initializes shared variables, and for coexistence mode binds the context to the adapter.
- Hardware init reads the efuse/programmed BT-exist flag via `rtl_get_hwpg_bt_exist()`, then calls `exhalbtc_init_hw_config()` and `exhalbtc_init_coex_dm()`.
- Most notification wrappers null-check the context, then call the corresponding `exhalbtc_*` function. IPS leave additionally injects scan start/finish notifications to recover coexistence state when no scan follows RF-on.
- BT MP C2H handling validates length and extid, derives the sequence from the high nibble of byte 2, updates the matching `bt_info` field, logs completion, and signals the completion object.
- `rtl_btc_switch_band_notify()` maps rtlwifi band/scanning state to coexistence switch types, while the Wi-Fi-only variant passes a boolean 5 GHz state to the Wi-Fi-only layer.

## Dependencies

- Includes `../wifi.h`, Linux `vmalloc.h` and `module.h`, `rtl_btc.h`, and `halbt_precomp.h`.
- Depends on context macros from `halbtcoutsrc.h` and shared `exhalbtc_*` functions.
- Uses rtlwifi fields under `rtlpriv->btcoexist`, `rtlhal->current_bandtype`, and `mac80211` link state.
- Uses endian helpers to decode BT response data.

## Integration Points

- The rest of rtlwifi obtains this module's operation table through exported `rtl_btc_get_ops_pointer()`.
- The shared coexistence layer owns the actual chip dispatch; this file is the bridge from rtlwifi events to that layer.
- `rtl_btc_btmpinfo_notify()` is paired with `halbtc_send_bt_mp_operation()` in `halbtcoutsrc.c` through request numbers and `bt_mp_comp`.
- EDCA adjustment in `rtl_btc_is_disable_edca_turbo()` directly writes register `0x504` based on uplink/downlink traffic.

## Risks

- `rtl_btc_get_ampdu_cfg()` writes `*reject_agg` and `*ctrl_agg_size` in the null-context case without checking those output pointers, unlike the non-null case.
- BT MP parsing reads bytes beyond the minimum four-byte length for several sequences; callers must supply sufficiently long payloads for those response types.
- `rtl_btc_is_bt_disabled()` notes that `bt_disabled` appears never initialized or set, so the value may be unreliable.
- Context allocation does not check for allocation failure before calling shared initialization, relying on those functions to handle null context pointers.
- EDCA writes are unconditional from the caller perspective and always return true, so the function both queries and mutates hardware state.

## Test/Build Signals

- Build signal: `rtl_btc_get_ops_pointer()` is exported and all operation table members must match the `struct rtl_btc_ops` definition.
- Runtime signal: driver init should allocate/bind contexts before any notification path; halt/deinit should free both coexistence and Wi-Fi-only contexts.
- Behavioral signal: BT MP queries should complete via `rtl_btc_btmpinfo_notify()` without timeouts, and coexistence debug output should reflect parsed BT firmware/version/AFH/BLE/device data.
- Failure signal: null context returns suppress coexistence actions, so missing init is visible as no H2C/register coexistence activity.
