# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/eeprom.c

## Purpose
This file loads, validates, and interprets MT76x0 EEPROM/eFuse calibration data. It extracts MAC address, chip capabilities, frequency/temperature offsets, RX gain, per-rate transmit power, and per-channel target power used by initialization and PHY code.

## Important APIs/data structures
Exported helpers are `mt76x0_eeprom_init()`, `mt76x0_read_rx_gain()`, `mt76x0_get_tx_power_per_rate()`, and `mt76x0_get_power_info()`. Important data comes from the mt76x02 EEPROM map through `mt76x02_eeprom_get()`, `mt76x02_eeprom_copy()`, and related helpers. The code updates `dev->mt76.eeprom.data`, `dev->mphy.macaddr`, `dev->mphy.cap`, `dev->cal.rx`, `dev->rate_power`, and channel power fields.

## Control flow
Initialization calls `mt76x0_load_eeprom()`, which first tries `mt76_eeprom_init()` and validates found data with `mt76x0_check_eeprom()`. If no valid EEPROM blob is found, it checks eFuse physical usage and reads the full 512-byte EEPROM image from eFuse. `mt76x0_eeprom_init()` then reports version/FAE, copies the MAC address, applies EEPROM override, programs the MAC address, derives chip capabilities, and stores frequency and temperature calibration offsets.

Power helpers decode EEPROM fields into mt76x02 rate-power structures. `mt76x0_get_tx_power_per_rate()` fills CCK/OFDM/HT/VHT offsets and applies BW delta unless TSSI is enabled. `mt76x0_get_power_info()` selects per-channel target power using a channel-to-EEPROM offset map or TSSI target-power logic. `mt76x0_read_rx_gain()` reads LNA/RSSI offsets and clamps invalid RSSI offsets to zero.

## Dependencies
The file depends on `mt76x0.h`, `eeprom.h`, `../mt76x02_phy.h`, Linux firmware/platform helpers, MTD headers, unaligned access helpers, and shared mt76x02 EEPROM/PHY routines. It also depends on chip predicates such as `is_mt7630()` and driver flags such as `dev->no_2ghz`.

## Integration points
`mt76x0_init_hardware()` calls `mt76x0_eeprom_init()` before PHY initialization. `mt76x0_init_txpower()` and `mt76x0_phy_set_txpower()` call the power helpers to configure channel and runtime transmit power. `mt76x0_phy_set_channel()` calls `mt76x0_read_rx_gain()` after channel changes.

## Risks
EEPROM parsing is sensitive to invalid or partially programmed eFuse data. The eFuse usage check rejects default EEPROM layouts with too few programmed blocks, which can prevent unsupported devices from probing. The per-channel mapping uses nearest/paired channel offsets and special 5 GHz cases, so new channel support requires careful updates. Invalid EEPROM fields are sometimes sanitized and sometimes only logged, making bad calibration data a runtime quality risk rather than always a hard failure.

## Test/build signals
Expected runtime logs include EEPROM version/FAE and no "EEPROM data check failed" or "driver does not support default EEPROM" errors. Tests should cover EEPROM-file override, eFuse fallback, MT7610/MT7630 IDs, 2 GHz and 5 GHz power derivation, TSSI-enabled and TSSI-disabled paths, and channel changes that refresh RX gain.
