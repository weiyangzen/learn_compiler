# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalBtc8723b1Ant.h

## Purpose

`HalBtc8723b1Ant.h` defines the public data contract and notification API for RTL8723B one-antenna Bluetooth coexistence. It declares BT info bit masks, coexistence thresholds, status/algorithm enums, the dynamic-management and station-observation state structs, and the exported `EXhalbtc8723b1ant_*` functions implemented by `HalBtc8723b1Ant.c`.

This header is the integration surface between the generic BTC coexistence framework and the 8723B one-antenna policy implementation.

## Important APIs/Data Structures

- BT info bit masks describe profile/activity flags in C2H BT info: FTP/PAN, A2DP, HID, SCO busy, ACL busy, inquiry/page, SCO/eSCO, and connection.
- `BT_INFO_8723B_1ANT_A2DP_BASIC_RATE()` checks an extended-info bit for A2DP basic-rate behavior.
- `BTC_RSSI_COEX_THRESH_TOL_8723B_1ANT` and `BT_8723B_1ANT_WIFI_NOISY_THRESH` provide coexistence hysteresis/noise thresholds.
- BT info source enum distinguishes Wi-Fi firmware, BT response, and BT active-send sources.
- BT status enum represents non-connected idle, connected idle, inquiry/page, ACL busy, SCO busy, and ACL/SCO busy.
- Wi-Fi status enum represents disconnected idle, disconnected association/auth/scan, connected scan, connected special packet, connected idle, and connected busy.
- Coexistence algorithm enum names profile combinations such as SCO, HID, A2DP, PAN EDR/HS, and combinations of HID/A2DP/PAN.
- `struct coex_dm_8723b_1ant` stores current/previous coexistence decisions, PS-TDMA parameters, power-save values, coexistence table/register backups, algorithm state, rate-mask decisions, retry/AMPDU policy, ARP count, and error condition.
- `struct coex_sta_8723b_1ant` stores observed BT/Wi-Fi runtime state, profile existence flags, power-save flags, traffic counters, RSSI state, C2H buffers/counters, retry/page flags, scan AP count, CRC counters, CCK lock state, coexistence table type, and forced LPS state.
- Public functions cover power-on, hardware init, coexistence init, IPS/LPS/scan/connect/media/special-packet/BT-info/halt/PNP/periodic notifications.

## Control Flow

The header contains no executable flow, but its declarations define the expected lifecycle. The driver powers on and initializes hardware/coexistence DM, then sends event notifications for power-save, scan, connect, media, special packets, BT info, periodic maintenance, and shutdown/suspend states. The implementation uses the structs to compare previous and current decisions before programming hardware.

## Dependencies

The header assumes basic driver integer and boolean types (`u8`, `u16`, `u32`, `s8`, `bool`) and bit macros such as `BIT0` through `BIT7` are already available through the including BTC/HAL headers. It references `struct btc_coexist` without defining it, so including code must provide the BTC framework declarations.

The enum values and struct fields are tightly coupled to `HalBtc8723b1Ant.c`, firmware C2H/H2C formats, and one-antenna RTL8723B coexistence register policy.

## Integration Points

- `HalBtc8723b1Ant.c` implements every exported function and uses both state structs.
- Generic BTC dispatch code can include this header to call the 8723B one-antenna notification hooks.
- Firmware BT info parsing uses the bit masks and source enums.
- Coexistence decision code uses the BT/Wi-Fi status and algorithm enums to route policy actions.
- HAL power and PNP paths use the exported notification functions to keep antenna/path and PS-TDMA state synchronized with device lifecycle.

## Risks

- Struct field names are part of an internal contract with the C implementation. Renaming or changing types requires coordinated updates across all coexistence code.
- The state structs store previous/current values for change detection; incorrect initialization can suppress needed hardware writes or cause repeated writes.
- The C2H BT info arrays are fixed at `[BT_INFO_SRC_8723B_1ANT_MAX][10]`; implementations must validate incoming lengths before indexing.
- The header exposes many profile-combination algorithms, but implementation support may be partial or folded into common action paths.
- Threshold constants tune coexistence behavior; changing them can affect both Wi-Fi performance and BT responsiveness.

## Test/Build Signals

Build signals include successful inclusion wherever `struct btc_coexist`, integer aliases, bool, and bit macros are visible. Missing declarations should appear as compile errors in BTC/HAL integration files.

Runtime validation is indirect through the C implementation: all notification hooks should be callable in the expected lifecycle order, BT info bit masks should map correctly to observed profile flags, and previous/current state fields should prevent redundant hardware writes while still responding to actual status changes.
