# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/eeprom.h

## Purpose
MT76x2 EEPROM interpretation header. It defines 5GHz calibration channel groups, TX power information structures, temperature compensation structure, exported EEPROM helper prototypes, and feature-detection inlines.

## Important APIs/Data Structures
Important data structures are `enum mt76x2_cal_channel_group`, `struct mt76x2_tx_power_info`, and `struct mt76x2_temp_comp`. Inline helpers detect external LNA, temperature TX ALC, and TSSI enablement from EEPROM fields.

## Control Flow
No standalone flow. Consumers call the exported helpers after EEPROM load and during channel/power calibration; the inlines read EEPROM configuration to decide which compensation path applies.

## Dependencies
Depends on shared `mt76x02_eeprom.h`, mt76x02 device state, cfg80211 channel band state, and EEPROM NIC configuration fields.

## Integration Points
Included by mt76x2 EEPROM, init, MCU, and PHY code. It is the calibration-data contract between persistent EEPROM contents and runtime RF setup.

## Risks
Misinterpreting TSSI/temp ALC/external LNA bits changes calibration behavior and may violate power limits or degrade receive sensitivity. Struct field units are implicit and must match implementation.

## Test/Build Signals
Build coverage comes from mt76x2 common objects. Runtime validation appears through txpower tables, gain setup, and compensation debug/state changes during calibration.
