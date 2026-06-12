# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_bt_coexist.h

## Purpose
This header defines RTL8723AE Bluetooth coexistence state bits, thresholds, mechanism ids, profile flags, register offsets, and helper prototypes used by both coexistence implementation files.

## Important APIs/Data Structures
- Register offsets `REG_HIGH_PRIORITY_TXRX` and `REG_LOW_PRIORITY_TXRX` name BT priority counters.
- Threshold macros define RSSI hysteresis levels used by coexistence policy.
- `BT_COEX_STATE_*` bits encode Wi-Fi mode, RSSI, traffic direction, BT activity/profile, and BT info categories in `rtlpriv->btcoexist.cstate`/`cstate_h`.
- Mechanism/profile constants identify SCO, HID, A2DP, PAN, and combinations.
- Prototypes expose all-off, RSSI, balance, AGC, BB backoff, Wi-Fi state, aggregate rejection, and state query helpers.

## Control Flow
No executable flow lives here. The constants drive state-machine branches in `hal_bt_coexist.c` and `hal_btc.c`.

## Dependencies
It includes `../wifi.h` for rtlwifi/mac80211 types and bit macros. It is included by `btc.h`, `hal_btc.h`, and coexistence C files.

## Integration Points
The header is the shared contract between the general coexistence helpers and the RTL8723A-specific policy engine. Dynamic management invokes coexistence through these prototypes, and firmware/H2C code receives commands built from these state decisions.

## Risks
The state bits occupy both low and high positions in a 32-bit field; collisions or wrong masks produce incorrect policy. Threshold changes alter hysteresis and may cause policy flapping. Mechanism constants must stay aligned with switch logic in `hal_btc.c`.

## Test/Build Signals
Compile success validates shared prototypes and bit names. Runtime validation comes from correct coexistence mechanism selection and no repeated unnecessary state changes in debug logs.
