# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/rf.h

## Purpose
`rf.h` declares the RTL8192EE RF6052 helper interface and the maximum RF transmit-power constant used by this RF support layer.

## Important APIs/Data Structures
- `RF6052_MAX_TX_PWR` is defined as `0x3F`.
- `rtl92ee_phy_rf6052_set_bandwidth(struct ieee80211_hw *hw, u8 bandwidth)` updates RF bandwidth programming.
- `rtl92ee_phy_rf6052_config(struct ieee80211_hw *hw)` performs RF6052 initialization and path table loading.

## Control Flow
The header has no executable flow. It exposes RF configuration functions that `phy.c` calls during initialization and bandwidth changes.

## Dependencies
- Requires `struct ieee80211_hw` and fixed-width integer types from surrounding kernel/rtlwifi headers.
- Implemented by `rf.c`; the implementation calls back into `phy.c` for table loading and RF register access.

## Integration Points
- Included by `phy.c` so generic PHY setup can delegate RF6052-specific work.
- Included by `rf.c` for prototype consistency.
- Included by `hw.c` indirectly through PHY initialization dependencies.

## Risks
- The header exposes only a small API; there is no capability flag for supported RF paths or bandwidths, so callers must already know RTL8192EE constraints.
- `RF6052_MAX_TX_PWR` must remain consistent with transmit-power clamping elsewhere in PHY code.

## Test/Build Signals
- Compilation validates function definitions in `rf.c` against these prototypes.
- Runtime validation occurs through callers observing RF configuration success/failure and bandwidth behavior.
