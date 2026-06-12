# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/eeprom.c

## Purpose
MT76x2-specific EEPROM/OTP loader and calibration-data interpreter. It validates EEPROM identity, optionally merges calibration-free eFUSE data, extracts MAC address, RX gain, rate-power tables, per-channel power info, and temperature compensation data.

## Important APIs/Data Structures
Important APIs are `mt76x2_eeprom_init`, `mt76x2_read_rx_gain`, `mt76x2_get_rate_power`, `mt76x2_get_power_info`, and `mt76x2_get_temp_comp`. Internal helpers classify 5GHz channel groups, merge OTP data, sign-extend offsets, and validate chip IDs.

## Control Flow
EEPROM init loads EEPROM storage, allocates OTP, reads eFUSE, validates or substitutes data, parses shared hardware capabilities, reads MAC address, applies overrides, and clears the local-admin bit. Channel setup calls RX gain/power helpers to choose group-specific LNA/RSSI offsets and target/delta power values for each chain and bandwidth.

## Dependencies
Depends on shared EEPROM helpers, mt76 EEPROM core, device tree property `mediatek,eeprom-merge-otp`, unaligned access, cfg80211 channel data, and mt76x2-specific EEPROM field semantics.

## Integration Points
Called during PCI hardware initialization and PHY channel/txpower setup. Its outputs feed `dev->mphy.macaddr`, band capabilities, `dev->cal.rx`, rate-power tables, channel max power, TSSI, and temperature compensation.

## Risks
EEPROM validity and OTP merge logic are hardware-specific; bad data can miscalibrate RF power/gain or reject devices. The cal-free merge is guarded by device tree and several sentinel checks but remains sensitive to field offsets.

## Test/Build Signals
Build requires shared EEPROM and mt76x2 headers. Runtime signals include no EEPROM check failure, correct MAC address, sane txpower/channel lists, RSSI calibration, and temperature/TSSI compensation behavior.
