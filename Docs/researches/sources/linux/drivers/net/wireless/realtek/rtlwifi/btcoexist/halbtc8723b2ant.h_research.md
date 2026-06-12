# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b2ant.h

## Purpose

This header defines the RTL8723B two-antenna Bluetooth coexistence contract. It names BT info bits, RSSI thresholds, BT status values, coexistence algorithms, runtime state structures, and the external notification API implemented by `halbtc8723b2ant.c`.

## Important APIs/Data Structures

- `BT_INFO_8723B_2ANT_B_*` bit macros define the second byte of BT info reports: FTP/PAN, A2DP, HID, SCO busy, ACL busy, inquiry/page, SCO/eSCO, and connection.
- `BTC_RSSI_COEX_THRESH_TOL_8723B_2ANT`, `BT_8723B_2ANT_WIFI_RSSI_COEXSWITCH_THRES`, and `BT_8723B_2ANT_BT_RSSI_COEXSWITCH_THRES` define hysteresis and antenna/TDMA switching thresholds used by the C policy.
- `enum BT_INFO_SRC_8723B_2ANT` indexes C2H report sources from WiFi firmware, BT response, and active BT send.
- `enum BT_8723B_2ANT_BT_STATUS` is the normalized BT activity state used by the coexistence decision path: non-connected idle, connected idle, inquiry/page, ACL busy, SCO busy, ACL+SCO busy, and max/undefined.
- `enum BT_8723B_2ANT_COEX_ALGO` enumerates profile algorithms, including SCO, HID, A2DP, PAN HS, PAN EDR, PAN+A2DP, PAN+HID, HID+A2DP+PAN, and HID+A2DP.
- `struct coex_dm_8723b_2ant` is the desired/previous mechanism state for firmware, software, algorithm, power-save, coexistence table, DAC swing, low penalty RA, and 1.5-antenna switching decisions.
- `struct coex_sta_8723b_2ant` is the observed station state for BT profile presence, power state, counters, BT RSSI, C2H history, scan AP count, CRC counters, forced LPS, and A2DP bit pool.
- The external API consists of `ex_btc8723b2ant_*` functions for initialization, power-on, pre-firmware setup, IPS/LPS/scan/connect/media/special-packet/BT-info/halt/periodic/PNP notifications, and seq-file coexistence display.

## Control Flow

- The header does not execute logic; it defines the values consumed by the paired C file.
- BT info macros are used when `ex_btc8723b2ant_bt_info_notify()` decodes firmware C2H payloads into `coex_sta_8723b_2ant` profile flags and `coex_dm_8723b_2ant.bt_status`.
- Algorithm enum values are produced by profile classification and consumed by the coexistence runner to select profile-specific action functions.
- RSSI constants feed the BT/WiFi RSSI state helpers and the two-antenna to 1.5-antenna PS-TDMA translation in the implementation.
- The exported callbacks form the lifecycle boundary: higher-level rtlwifi coexistence code calls these functions when WiFi state, power state, firmware state, or BT C2H reports change.

## Dependencies

- The header assumes common kernel/driver definitions are already available through the including precompiled header path: `bool`, `u8`, `u32`, `struct btc_coexist`, `struct seq_file`, and bit macros such as `BIT0` through `BIT7`.
- Its structures are tightly coupled to `halbtc8723b2ant.c`, which owns the global instances and interprets every field.
- External callers must understand the notification type constants passed to the callbacks, such as `BTC_IPS_ENTER`, `BTC_LPS_ENABLE`, `BTC_SCAN_START`, `BTC_ASSOCIATE_START`, `BTC_MEDIA_CONNECT`, packet types, and PNP states.

## Integration Points

- Included through the Realtek coexistence build so rtlwifi code can dispatch chip-specific coexistence events to the `ex_btc8723b2ant_*` functions.
- The `struct coex_dm_8723b_2ant` and `struct coex_sta_8723b_2ant` layouts are internal to this chip module but need to remain synchronized with debug display and action logic in the C implementation.
- The BT info source enum sizes the `bt_info_c2h` and `bt_info_c2h_cnt` arrays, so adding a source requires updating both decoding and display logic.
- The algorithm enum values are part of local diagnostics and switch statements; changing their numeric order affects debug output and action selection.

## Risks

- There is no standalone include guard namespace beyond `_HAL8723B_2_ANT`; accidental duplicate or missing common includes would surface only when compiled through the expected Realtek precompiled header path.
- The state structs mix firmware mechanism state, software mechanism state, hardware table snapshots, and policy observations. Adding fields without initializing them in the C file can create stale policy behavior.
- RSSI thresholds are policy constants. Small changes can alter TDMA type translation, BT power reduction, and coexistence table selection under marginal RF conditions.
- The C file assumes `BT_INFO_SRC_8723B_2ANT_MAX` matches the real number of sources and that C2H payload buffers fit the fixed `[10]` byte storage.
- Exported callback prototypes are the integration ABI for this chip-specific module; signature drift breaks dispatcher calls even if the implementation still builds locally.

## Test/Build Signals

- Build signal: this header should compile cleanly when included through `halbt_precomp.h` and should match every `ex_btc8723b2ant_*` definition in the C file.
- Static signal: all enum values used in C switch statements should remain defined here, especially every `BT_8723B_2ANT_COEX_ALGO_*` value.
- Runtime signal: debug output from the C file should show meaningful profile flags, BT info source labels, coexistence algorithm numbers, and threshold-dependent RSSI state transitions.
- Compatibility signal: callers should be able to invoke every declared notification callback with the shared `struct btc_coexist *` and notification type conventions used by the Realtek coexistence core.
