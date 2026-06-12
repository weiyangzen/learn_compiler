# Research: sources/linux/drivers/net/wireless/mediatek/mt76/eeprom.c

## Purpose
This common mt76 file loads EEPROM/calibration data from firmware-described sources and applies regulatory power-limit tables from device tree. It also provides shared MAC address override handling for chip drivers such as mt7603.

## Important APIs/Data Structures
- `mt76_get_of_data_from_mtd()` reads EEPROM bytes from the `mediatek,mtd-eeprom` phandle and optional offset.
- `mt76_get_of_data_from_nvmem()` reads the named nvmem cell, usually `"eeprom"`.
- `mt76_eeprom_init()` allocates `dev->eeprom.data` and tries inline DT data, MTD, then nvmem.
- `mt76_eeprom_override()` reads `of_get_mac_address()` into `phy->macaddr`, falling back to a random address.
- `mt76_find_power_limits_node()`, `mt76_find_channel_node()`, and `mt76_get_rate_power_limits()` interpret `power-limits` child nodes into `struct mt76_power_limits`.

## Control Flow
Chip-specific EEPROM initialization calls `mt76_eeprom_init()`, which allocates the debugfs blob backing store and delegates to `mt76_get_of_eeprom()`. The lookup order is explicit `mediatek,eeprom-data`, then MTD, then nvmem. Power-limit lookup later selects a regional child by country or DFS region, selects the band and channel range, then clamps rate and path arrays against target power and NSS deltas.

## Dependencies
The file depends on OF, nvmem, optional MTD, endian helpers, cfg80211 region/channel types, and mt76 chipset helpers such as `is_mt799x()` and `mt76_tx_power_path_delta()`.

## Integration Points
Chip drivers use the exported EEPROM helpers during probe before registering the mac80211 device. `dev->eeprom` and `dev->otp` are debugfs blobs, and `dev->alpha2`/`dev->region` connect regulatory state to power-limit selection.

## Risks
Bad DT offsets, short nvmem cells, or mismatched endian data can silently produce invalid calibration. The power-limit parser trusts array ordering and lengths from DT; malformed tables can cap rates incorrectly or leave `max_power` at the default negative sentinel.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_MTD` and `CONFIG_NL80211_TESTMODE`. Runtime signals include valid EEPROM blob size, stable MAC address selection, no MTD/nvmem read errors, and expected per-channel tx power limits after regulatory setup.
