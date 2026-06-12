# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_phy.c

## Purpose
Shared PHY helper implementation for RX/TX path selection, bandwidth/band programming, rate-power table manipulation, transmit-power register writes, VGA gain adaptation, and AGC initialization.

## Important APIs/Data Structures
Important APIs are `mt76x02_phy_set_rxpath`, `mt76x02_phy_set_txdac`, `mt76x02_get_max_rate_power`, `mt76x02_limit_rate_power`, `mt76x02_add_rate_power_offset`, `mt76x02_phy_set_txpower`, `mt76x02_phy_set_bw`, `mt76x02_phy_set_band`, `mt76x02_phy_adjust_vga_gain`, and `mt76x02_init_agc_gain`.

## Control Flow
Helpers read the chainmask to enable RX/TX paths, convert rate-power arrays into packed TX power registers, map channel widths to BBP AGC/core bandwidth fields, set 2GHz/5GHz band bits, adjust AGC gain based on false CCA counts, and snapshot initial AGC gains after channel calibration.

## Dependencies
Depends on shared register definitions, mt76 register accessors, cfg80211 channel width/band enums, and `struct mt76x02_rate_power`/calibration state from the common header.

## Integration Points
Called from mt76x2 channel setup, txpower initialization, channel gain calibration, DFS AGC adjustment, and device start paths. It forms the low-level register interface beneath chip-specific PHY code.

## Risks
Power table packing and channel-width mapping are hardware-sensitive. VGA adjustment uses simple thresholds that may affect noisy environments. Incorrect chainmask interpretation can disable RF paths.

## Test/Build Signals
Build requires shared PHY prototypes and register masks. Runtime signals include correct antenna/chain operation, expected channel width behavior, txpower compliance, stable false CCA counters, and sane AGC debugfs values.
