# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/iwl-spectrum.h

## Purpose
This header defines compact IEEE 802.11 measurement and spectrum-management structures used by iwlegacy for measurement requests and basic measurement reports.

## Important APIs/Data Structures
- `IEEE80211_BASIC_MAP_*` flags describe basic report map bits for BSS, OFDM, unidentified signal, radar, and unmeasured channel state.
- `struct ieee80211_basic_report` contains `channel`, `start_time`, `duration`, and `map`, packed to match on-air or firmware-facing format.
- `IEEE80211_MEASUREMENT_ENABLE`, `IEEE80211_MEASUREMENT_REQUEST`, and `IEEE80211_MEASUREMENT_REPORT` define measurement request mode bits.
- Report type values include `IEEE80211_REPORT_BASIC`, `IEEE80211_REPORT_CCA`, and `IEEE80211_REPORT_RPI`.
- `struct ieee80211_measurement_params` stores channel, start time, and duration for a measurement.

## Control Flow
There is no executable control flow. The data structures define how measurement parameters and basic reports are represented when the driver builds or interprets spectrum-management related data.

## Dependencies
- Uses fixed-width kernel integer types and little-endian annotations such as `__le64` and `__le16`.
- Intended to be included by iwlegacy command/notification code that needs 802.11 measurement formats.

## Integration Points
- `struct il_priv` in `common.h` caches an `il_spectrum_notification` and a `measurement_status`, and measurement handlers declared in `common.h` process spectrum measurement notifications.
- The packed structures are integration boundaries with firmware or 802.11 management payloads where byte layout matters.

## Risks
- Packed field order and endian annotations must remain stable; changing them can corrupt measurement payload interpretation.
- The map and mode enums reserve several bits; consuming code must avoid assigning unsupported meanings to reserved values.
- This file is small, so semantic errors are likely to appear only when measurement commands or reports are exercised.

## Test/Build Signals
- Build signal is successful compilation of spectrum-measurement users with these definitions.
- Runtime signal is correct parsing and reporting of spectrum measurement notifications, especially radar/unmeasured/basic-report map bits.
