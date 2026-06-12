# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b1ant.h

## Purpose

This header defines the RTL8723B one-antenna coexistence contract. It provides BT info bit definitions, one-antenna RSSI/noisy thresholds, BT info source/status/Wi-Fi status/coexistence algorithm enums, the main dynamic-management and station-observation structures, and the public notification/debug prototypes implemented by `halbtc8723b1ant.c`.

## Important APIs and Data Structures

- BT info bit masks:
  - `BT_INFO_8723B_1ANT_B_FTP`, `A2DP`, `HID`, `SCO_BUSY`, `ACL_BUSY`, `INQ_PAGE`, `SCO_ESCO`, and `CONNECTION` decode BT info report status bits.
  - `BT_INFO_8723B_1ANT_A2DP_BASIC_RATE()` tests the BT extension bit that indicates A2DP basic-rate mode.
- Policy constants:
  - `BTC_RSSI_COEX_THRESH_TOL_8723B_1ANT` provides RSSI hysteresis tolerance.
  - `BT_8723B_1ANT_WIFI_NOISY_THRESH` defines the scan AP count threshold used by noisy Wi-Fi decisions.
- Enums:
  - `_BT_INFO_SRC_8723B_1ANT` identifies Wi-Fi firmware, BT response, and BT auto-report C2H sources.
  - `_BT_8723B_1ANT_BT_STATUS` describes BT idle/busy states.
  - `_BT_8723B_1ANT_WIFI_STATUS` describes Wi-Fi disconnected, scanning/associating, connected special packet, idle, and busy states.
  - `_BT_8723B_1ANT_COEX_ALGO` enumerates profile-combination algorithms, although the C file mostly dispatches by Wi-Fi status/profile-specific action helpers rather than a single public algorithm switch.
- `struct coex_dm_8723b_1ant`:
  - Tracks antenna position, firmware mechanisms, PS-TDMA parameters, auto TDMA, BT auto report, LPS/RPWM, low-penalty RA, coexistence table registers, Tx register backups, current algorithm/status, Wi-Fi channel H2C bytes, RA/ARFR/retry/AMPDU policy, ARP count, and error condition.
- `struct coex_sta_8723b_1ant`:
  - Tracks BT disabled/link/profile/high-priority-link state, profile count, abnormal scan, IPS/LPS, special-packet period, BT priority counters, RSSI/retry/C2H state, Tx/Rx mask, WHCK/inquiry/remote-name flags, high-priority Wi-Fi task state, scan AP count, CCK lock, force LPS, coexistence table type, CRC counters, wrong-profile notifications, A2DP bitpool, and cut version.
- Public APIs:
  - `ex_btc8723b1ant_power_on_setting()`, `init_hwconfig()`, `init_coex_dm()`, `ips_notify()`, `lps_notify()`, `scan_notify()`, `connect_notify()`, `media_status_notify()`, `special_packet_notify()`, `bt_info_notify()`, `rf_status_notify()`, `halt_notify()`, `pnp_notify()`, `periodical()`, and `display_coex_info()`.

## Control Flow

The header establishes the vocabulary used by the C implementation. The surrounding coexistence core calls the exported functions for power-on, hardware initialization, Wi-Fi lifecycle events, BT C2H reports, RF/PNP/halt events, periodic polling, and diagnostic display. Those functions then update `coex_sta`, choose policy into `coex_dm`, and drive firmware/register operations.

The `_BT_8723B_1ANT_WIFI_STATUS` enum is especially relevant to one-antenna control flow: it lets the implementation distinguish disconnected scan/association, connected scan, connected special-packet protection, connected idle, and connected busy while selecting PS-TDMA and coexistence tables.

## Dependencies

- The header requires common kernel/rtlwifi definitions in the including context: `u8`, `u16`, `u32`, `bool`, `BIT*`, `struct btc_coexist`, and `struct seq_file`.
- Public prototypes depend on common notification constants for IPS, LPS, scan, connect, media, packet, RF, and PNP states.
- The state structures mirror the implementation file and are tightly coupled to firmware C2H/H2C formats, BT profile semantics, and hardware register policy.

## Integration Points

- This header is the declaration point for the RTL8723B one-antenna callback surface consumed by the common Realtek coexistence dispatcher.
- BT info masks bind the driver to the BT firmware report format.
- `coex_dm_8723b_1ant` fields are used to avoid redundant firmware/register writes and to provide debug visibility through `display_coex_info()`.
- `coex_sta_8723b_1ant` fields bridge raw firmware reports, Wi-Fi notifications, traffic counters, inferred profiles, and final policy decisions.

## Risks

- The header declares `ex_btc8723b1ant_pnp_notify()` twice with different parameter names but identical types. This is harmless in C but indicates declaration duplication that can confuse maintenance.
- Fixed-size BT info arrays are 10 bytes per source; implementation safety depends on upstream length validation.
- The enum names use leading underscores, which are generally reserved in C naming conventions. In kernel driver context this may be tolerated, but it is not ideal for new interfaces.
- The large state structures mix live observation, inferred state, and previous policy state. Incorrect reset or stale values can cause wrong antenna, power-save, or TDMA decisions.

## Test and Build Signals

- Build validation should catch prototype mismatches with `halbtc8723b1ant.c` and missing common type/macro dependencies.
- Static review should confirm all public prototypes have definitions and callers use the right notification constants.
- Runtime validation is indirect through the C file's display function and hardware behavior: BT status/profile flags, Wi-Fi status, LPS/RPWM, coex table type, PS-TDMA bytes, antenna position, rate mask, aggregation settings, CCK lock, CRC counters, and BT priority counters should track expected scenarios.
