# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-utils.h

## Purpose
`iwl-utils.h` declares shared utility helpers for iwlwifi TX segmentation, beacon IE offset lookup, and negative-dBm averaging.

## Important APIs/Data Structures
- `iwl_tx_tso_segment()` is declared under `CONFIG_INET`; otherwise a warning stub returns `-1`.
- `iwl_find_ie_offset()` finds an information element by EID in a beacon frame and returns its byte offset from frame start.
- `iwl_average_neg_dbm()` is declared for signal/noise averaging.

## Control Flow
The inline IE helper validates that the frame contains the variable beacon area, subtracts the fixed header size, delegates to `cfg80211_find_ie()`, and returns zero when missing or malformed.

## Dependencies
It depends on cfg80211, SKB/network types from included users, and mac80211 management-frame layout.

## Integration Points
TX code uses the TSO helper when INET/GSO support is available. Beacon parsing paths can use `iwl_find_ie_offset()` to locate IEs without duplicating frame-offset math. Measurement logic uses the dBm average implementation in `iwl-utils.c`.

## Risks
`iwl_find_ie_offset()` returns zero for both "not found" and an invalid/malformed frame; callers must treat zero carefully. The non-INET TSO stub warns and fails, so callers must handle a negative return when INET is unavailable.

## Test/Build Signals
Build coverage includes both `CONFIG_INET` and non-INET configurations. Runtime signals include correct IE offsets for valid beacons, graceful zero returns for missing IEs, and proper handling of TSO segmentation failures.
