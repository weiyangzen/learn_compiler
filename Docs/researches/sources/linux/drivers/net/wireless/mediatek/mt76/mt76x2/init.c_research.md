# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/init.c

## Purpose
MT76x2 common initialization helpers for SAR power, WLAN reset/state, default MAC register programming, and per-channel max transmit power initialization.

## Important APIs/Data Structures
Important APIs are `mt76x2_set_sar_specs`, `mt76x2_reset_wlan`, `mt76_write_mac_initvals`, and `mt76x2_init_txpower`. Static helper `mt76x2_set_wlan_state` toggles WLAN enable/clock bits.

## Control Flow
SAR setup validates channel definition, initializes SAR limits, computes per-chain power, and reapplies txpower when running. Reset toggles RF reset and WLAN enable/clock bits. MAC init writes a large default register table and protection defaults. Txpower init iterates supported channels, combines target/rate power, converts to combined 2x2 power, and clamps to regulatory max.

## Dependencies
Depends on shared registers, mt76 SAR helpers, EEPROM power helpers, cfg80211/mac80211 channel structures, and mt76 register-pair write API.

## Integration Points
Called from PCI MAC reset, device registration, config power changes, and SAR mac80211 ops. It provides common initialization for both bus variants through `mt76x2-common.o`.

## Risks
Register init values are copied from reference source and hardware-sensitive. SAR/per-chain conversion must remain consistent with 2x2 output math. Bad reset ordering can leave WLAN clocks or RF reset in the wrong state.

## Test/Build Signals
Build requires mt76x2 EEPROM/PHY headers and shared register definitions. Runtime signals include successful WLAN reset, correct channel max_power values, SAR updates taking effect, and stable MAC operation after init.
