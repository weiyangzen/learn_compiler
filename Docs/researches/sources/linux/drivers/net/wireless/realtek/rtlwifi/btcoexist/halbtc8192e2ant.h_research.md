# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8192e2ant.h

## Purpose

This header defines the RTL8192E two-antenna coexistence contract used by `halbtc8192e2ant.c` and the surrounding rtlwifi BT coexistence dispatcher. It provides BT info bit definitions, RSSI tolerance, BT info source/status/algorithm enums, the main dynamic-management and station-observation structures, and the public notification/debug function prototypes.

## Important APIs and Data Structures

- BT info bit masks:
  - `BT_INFO_8192E_2ANT_B_FTP`, `A2DP`, `HID`, `SCO_BUSY`, `ACL_BUSY`, `INQ_PAGE`, `SCO_ESCO`, and `CONNECTION` decode byte 1 of BT info reports.
- RSSI policy:
  - `BTC_RSSI_COEX_THRESH_TOL_8192E_2ANT` defines a hysteresis tolerance of 2 for BT/Wi-Fi RSSI state transitions.
- Enums:
  - `enum bt_info_src_8192e_2ant` identifies BT info report sources: Wi-Fi firmware, BT response, and BT auto-report.
  - `enum bt_8192e_2ant_bt_status` describes coarse BT state, from non-connected idle through ACL/SCO busy.
  - `enum bt_8192e_2ant_coex_algo` enumerates profile-combination algorithms such as SCO, HID, A2DP, PAN(EDR), PAN(HS), and mixed HID/A2DP/PAN cases.
- `struct coex_dm_8192e_2ant`:
  - Tracks previous/current firmware decisions: BT power decrease, firmware DAC swing, ignore WLAN activity, PS-TDMA type/parameters, TDMA adjustment state, BT auto-report.
  - Tracks previous/current software decisions: RF Rx LPF shrink, low-penalty RA, DAC swing, ADC backoff, AGC table, coexistence table register values, and limited DIG.
  - Stores backups for ARFR counters, retry limit, AMPDU max time, RF `0x1e`, current algorithm/status, Wi-Fi channel H2C bytes, spatial-stream type, rate mask, and Tx policy types.
- `struct coex_sta_8192e_2ant`:
  - Tracks BT profile existence, power-save state, BT priority counters, BT RSSI and RSSI state history, BT info C2H buffers and counters, inquiry/page state, retry count, and extension byte.
- Public APIs:
  - `ex_btc8192e2ant_init_hwconfig()`, `init_coex_dm()`, `ips_notify()`, `lps_notify()`, `scan_notify()`, `connect_notify()`, `media_status_notify()`, `special_packet_notify()`, `bt_info_notify()`, `stack_operation_notify()`, `halt_notify()`, `periodical()`, and `display_coex_info()`.

## Control Flow

The header itself has no executable control flow, but it defines the state and notification vocabulary used by the implementation. The typical flow is: hardware configuration, coexistence DM initialization, periodic or event-driven notifications from Wi-Fi and BT, decoding of BT profile/status bits into `coex_sta`, policy selection via `enum bt_8192e_2ant_coex_algo`, and application of firmware/software/hardware decisions stored in `coex_dm`.

The enum ordering is part of the implementation contract. `BT_INFO_SRC_8192E_2ANT_MAX` sizes the C2H report arrays, and `BT_8192E_2ANT_COEX_ALGO_*` values are used in switch dispatch inside the C file.

## Dependencies

- The header assumes common kernel and rtlwifi definitions are already available through the including translation unit: `u8`, `u16`, `u32`, `bool`, `BIT*` macros, `struct btc_coexist`, and `struct seq_file`.
- The public prototypes depend on common coexistence notification constants such as IPS/LPS/media/scan/connect packet types, although those constants are not defined in this header.
- Data structures are tightly coupled to the implementation file; field names directly mirror decisions and observations used by `halbtc8192e2ant.c`.

## Integration Points

- Included by the chipset coexistence build through the Realtek BT coexistence precompiled header or related include path.
- Provides the symbol declarations that allow the common coexistence dispatcher to call the 8192E 2-ant implementation.
- `struct coex_dm_8192e_2ant` and `struct coex_sta_8192e_2ant` are not opaque; the C file allocates static instances and uses fields directly.
- BT info masks integrate with firmware C2H report format, while channel-info and profile enums integrate with driver-to-firmware policy decisions.

## Risks

- The header exposes fixed-size BT info arrays of 10 bytes per source; implementation safety depends on report lengths matching that size.
- The enum names and values are implementation-facing ABI within this driver. Changing values without updating switch logic and debug expectations would break policy dispatch.
- The prototype `ex_btc8192e2ant_stack_operation_notify()` is declared here but no matching definition appears in the listed C file. This may be intentional dead API compatibility, but it is a build/link risk if referenced elsewhere.
- The structures mix persistent previous-state values, hardware backups, and live observations. Reinitialization must reset the right fields in the implementation to avoid stale policy.

## Test and Build Signals

- Header build validation requires compiling any translation unit that includes it with the common rtlwifi BT coexistence definitions in scope.
- A useful static check is that every public prototype declared here has a matching implementation or is intentionally unused by the common dispatcher.
- Runtime signals are indirect: if enum values or struct fields mismatch implementation expectations, symptoms appear as wrong algorithm display, wrong BT profile detection, invalid rate masks, or incorrect PS-TDMA/coexistence table state.
