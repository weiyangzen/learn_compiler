# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a2ant.h

## Purpose

This header defines the RTL8821A two-antenna coexistence contract. It provides Bluetooth info bit masks, RSSI thresholds, coexistence status and algorithm enums, the per-chip decision/state structures, and the exported notification hooks implemented by `halbtc8821a2ant.c`.

## Important APIs/Data Structures

- `BT_INFO_8821A_2ANT_B_*` masks describe C2H Bluetooth status byte fields for FTP/PAN, A2DP, HID, SCO busy, ACL busy, inquiry/page, SCO/eSCO, and connection existence.
- `_BT_INFO_SRC_8821A_2ANT` identifies whether BT info came from Wi-Fi firmware, BT response, or BT active reporting.
- `_BT_8821A_2ANT_BT_STATUS` normalizes decoded BT activity into idle, connected-idle, ACL busy, SCO busy, and combined busy states.
- `_BT_8821A_2ANT_COEX_ALGO` enumerates the coexistence actions for SCO, HID, A2DP, PAN HS/EDR, and mixed-profile cases.
- `struct coex_dm_8821a_2ant` stores mechanism state and previous/current values for firmware, software, coex-table, algorithm, and power-save decisions.
- `struct coex_sta_8821a_2ant` stores observed BT profile state, RSSI, C2H history, retry counters, WLAN CRC counters, priority counters, IPS/LPS flags, and other runtime observations.

## Control Flow

- The header does not implement logic, but it defines the inputs and state used by the C file's control flow.
- BT info notification code uses the bit masks to populate `coex_sta_8821a_2ant` and determine `_BT_8821A_2ANT_BT_STATUS`.
- The main coexistence dispatcher stores its selected `_BT_8821A_2ANT_COEX_ALGO` in `coex_dm_8821a_2ant` before invoking the matching profile action.
- Public declarations allow the shared coexistence layer to call chip-specific hooks for initialization, power management, connection events, BT info, halt/PNP, periodic work, and debug display.

## Dependencies

- The declarations require `struct btc_coexist`, `struct seq_file`, integer aliases, boolean type, and `BIT*` macros supplied by surrounding rtlwifi and kernel headers through `halbt_precomp.h`.
- The paired implementation uses shared constants from `halbtcoutsrc.h`, especially RSSI state names, power-save types, notification types, and `BTC_SET`/`BTC_GET` IDs.

## Integration Points

- Included by the btcoexist precompiled header path so `halbtcoutsrc.c` can dispatch to `ex_btc8821a2ant_*` functions.
- Defines the structure layout consumed only by the RTL8821A two-antenna implementation, making it the ABI between the C file's global state and its helper functions.
- The exported function prototypes are the chip-specific surface used by `exhalbtc_*` wrappers.

## Risks

- Enum values are part of switch logic and debug interpretation in the implementation; changing them without updating action dispatch can select the wrong coexistence policy.
- The C2H bit masks must match firmware payload layout exactly. Any mismatch corrupts profile detection.
- `coex_dm_8821a_2ant` contains many previous/current fields whose names encode cache semantics; adding fields without coherent update rules can suppress required hardware writes.
- The header has no include guard of its own beyond relying on the surrounding include pattern, so accidental repeated inclusion could matter if compiled differently.

## Test/Build Signals

- Build signal: all `ex_btc8821a2ant_*` prototypes must match the definitions in `halbtc8821a2ant.c` and calls in `halbtcoutsrc.c`.
- Runtime signal: BT C2H reports should set the expected profile booleans and algorithm values visible in coexistence debug output.
- Behavioral signal: RSSI threshold constants influence TDMA/coex-table switching; regressions show as unstable transitions around Wi-Fi RSSI 42 or BT RSSI 46.
