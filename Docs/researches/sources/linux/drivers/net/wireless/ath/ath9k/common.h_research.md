# Research: sources/linux/drivers/net/wireless/ath/ath9k/common.h

## Purpose
`common.h` is the shared ath9k common header. It includes mac80211/ath/hardware dependencies, pulls in common subheaders, defines RSSI/filtering helpers and beacon configuration state, and declares shared utility APIs.

## Important APIs/Data Structures
- Defines block-ack buffer constants, RSSI dummy/LPF constants, fixed-point RSSI macros, and `IEEE80211_MS_TO_TU()`.
- `struct ath_beacon_config` stores beacon interval, DTIM, bmiss timeout, enable flag, IBSS creator state, and computed TBTT/interval.
- Declares RX accept/postprocess, rate/RSSI process, crypto key type, channel conversion, stream count, TX power update, and crypto init helpers.

## Control Flow
- RSSI low-pass macros perform inline fixed-point filtering with threshold checks.
- The header itself has no function bodies beyond macros; runtime behavior is implemented in `common.c` and included subheaders.

## Dependencies
- Includes mac80211, parent `ath.h`, `hw.h`, `hw-ops.h`, and common init/beacon/debug/spectral headers.
- Consumers inherit a broad dependency surface from this central header.

## Integration Points
- Used by most common ath9k source files to share hardware, mac80211, beacon, debug, and spectral contracts.
- `struct ath_beacon_config` connects mac80211 BSS settings to beacon timer programming in `beacon.c` and `common-beacon.c`.

## Risks
- Macro semantics are global and can be hard to audit, especially RSSI fixed-point calculations.
- Adding includes here increases compile coupling across ath9k common code.
- Changes to `struct ath_beacon_config` require coordinated updates in all beacon paths.

## Test/Build Signals
- Compile-time use across ath9k common code is the primary validation.
- Runtime signals come from callers: RX handling, beacon timing, channel setup, crypto, and debug features.
