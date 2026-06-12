# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/fw.h

## Purpose
`fw.h` declares the RTL8192DU firmware download entry point.

## Important APIs and Data Structures
The single public API is `rtl92du_download_fw(struct ieee80211_hw *hw)`, returning an integer status. No local data structures are declared.

## Control Flow
The header has no executable flow. The declared function is called during hardware initialization to load and initialize device firmware.

## Dependencies
The prototype requires `struct ieee80211_hw` to be known to includers. The implementation uses shared RTL8192D firmware helpers and device registers.

## Integration Points
`fw.c` includes this header for consistency. `hw.c` includes it and calls `rtl92du_download_fw()` from `rtl92du_hw_init()`.

## Risks
Interface drift would break hardware initialization. Because firmware download is a required early bring-up step, any caller that omits this header and declares the function differently would be unsafe.

## Test and Build Signals
Compilation of `fw.c` and `hw.c` verifies the declaration. Runtime signals are successful firmware download and initialization during `rtl92du_hw_init()`.
