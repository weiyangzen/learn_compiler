# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a1ant.h

## Purpose

This header defines the RTL8821A one-antenna Bluetooth coexistence interface. It provides BT info bit definitions, RSSI tolerance, normalized BT and WiFi status enums, coexistence algorithm identifiers, one-antenna DM/station state structures, and the exported notification API implemented by `halbtc8821a1ant.c`.

## Important APIs/Data Structures

- `BT_INFO_8821A_1ANT_B_*` macros define BT C2H status bits for FTP/PAN, A2DP, HID, SCO busy, ACL busy, inquiry/page, SCO/eSCO, and connection.
- `BT_INFO_8821A_1ANT_A2DP_BASIC_RATE()` interprets bit 0 of the BT extended info byte as A2DP basic-rate state.
- `BTC_RSSI_COEX_THRESH_TOL_8821A_1ANT` defines RSSI hysteresis tolerance used by the RSSI state helpers in the C implementation.
- `enum _BT_INFO_SRC_8821A_1ANT` indexes C2H source arrays for WiFi firmware, BT response, and BT active-send reports.
- `enum _BT_8821A_1ANT_BT_STATUS` normalizes BT activity into non-connected idle, connected idle, inquiry/page, ACL busy, SCO busy, ACL+SCO busy, and max/undefined.
- `enum _BT_8821A_1ANT_WIFI_STATUS` names WiFi policy states used by one-antenna coexistence actions: non-connected idle, association/authentication/scan, connected scan, connected special packet, connected idle, and connected busy.
- `enum BT_8821A_1ANT_COEX_ALGO` enumerates profile algorithms for SCO, HID, A2DP, PAN HS/EDR, PAN+A2DP, PAN+HID, HID+A2DP+PAN, and HID+A2DP combinations.
- `struct coex_dm_8821a_1ant` stores mechanism state, backup WiFi rate-control values, selected algorithm, WiFi channel info, RA mask and limiter types, ARP count, and an error condition byte.
- `struct coex_sta_8821a_1ant` stores BT-disabled/profile flags, IPS/LPS flags, special-packet count, priority counters, BT RSSI and TX/RX mask state, C2H report history, inquiry/page state, high-priority WiFi task state, retry count, and BT extended info.
- Exported functions include initialization, IPS/LPS/scan/connect/media/special-packet/BT-info/halt/PNP/periodic/debug-display callbacks and a debug-control prototype.

## Control Flow

- The header itself is declarative; execution occurs in the paired C file.
- BT info bit macros and source enums drive `ex_btc8821a1ant_bt_info_notify()` parsing and C2H history storage.
- BT and WiFi status enums provide compact state values for coexistence action helpers, especially scan/connect/special-packet and connected idle/busy decisions.
- Algorithm enum values are produced by BT profile classification and consumed by the coexistence runner's switch over profile combinations.
- The exported callback prototypes define the boundary called by the rtlwifi coexistence core when hardware setup, WiFi power state, WiFi connection state, packet priority, BT C2H status, halt, PNP, or periodic events occur.

## Dependencies

- The header relies on common driver includes for `bool`, `u8`, `u16`, `u32`, `struct btc_coexist`, `struct seq_file`, and bit macros such as `BIT0` through `BIT7`.
- Its structs and enums are interpreted by `halbtc8821a1ant.c`; field additions require corresponding initialization, display, and policy updates there.
- External callers must supply notification type constants consistent with the Realtek coexistence framework, including IPS/LPS states, scan/associate/media states, packet types, and PNP states.

## Integration Points

- This header exposes the one-antenna RTL8821A coexistence callback surface to the Realtek rtlwifi coexistence dispatcher.
- `struct coex_dm_8821a_1ant` includes backup values for WiFi rate-control registers, making the header part of the contract for temporary TX limiting and restoration.
- `struct coex_sta_8821a_1ant` includes C2H history arrays sized by `BT_INFO_SRC_8821A_1ANT_MAX`, so C2H source changes require coordinated parser and display changes.
- WiFi status and coexistence algorithm enums are not userspace ABI, but they are a local integration contract between profile classification, WiFi-state actions, debug output, and switch statements in the implementation.

## Risks

- The header has no visible include guard in the listed content, so it depends on higher-level include discipline or compiler behavior in the existing include graph.
- `ex_btc8821a1ant_pnp_notify()` is declared twice with different parameter names but the same effective signature. This compiles in C but is a maintenance smell for API drift.
- `ex_btc8821a1ant_dbg_control()` is declared here; any missing or conditionally absent implementation must be handled elsewhere in the build, or linkage can fail when referenced.
- Fixed-size C2H buffers of 10 bytes require the C implementation to respect incoming report length; the header does not enforce bounds.
- The status and algorithm enums encode policy assumptions for a single-antenna radio. Reusing them for a different antenna design would select inappropriate path and TDMA behavior.

## Test/Build Signals

- Build signal: the paired C file should compile with these declarations and provide matching definitions for the exported callbacks used by the coexistence core.
- Static signal: C switch statements should cover the BT status, WiFi status, and algorithm enum values defined here without relying on undeclared constants.
- Runtime signal: debug display should report coherent BT profile flags, WiFi status handling, C2H source counters, algorithm choices, and restored WiFi rate-control state.
- Compatibility signal: scan/connect/media/special-packet/BT-info notification call sites should be able to use these prototypes without chip-specific type casts or alternate signatures.
