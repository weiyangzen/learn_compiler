# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/pci_phy.c

## Purpose
MT76x2 PCIe PHY/channel/calibration implementation. It configures channel width/primary index, rate power, TX delay, MCU channel/gain, antenna paths, initial and periodic calibrations, TSSI and temperature compensation, and radio start.

## Important APIs/Data Structures
Important APIs are `mt76x2_phy_set_channel`, `mt76x2_phy_set_antenna`, `mt76x2_phy_calibrate`, and `mt76x2_phy_start`. Internal helpers perform TSSI init calibration, channel calibration, and temperature compensation.

## Control Flow
Channel setup resets calibration state, computes hardware channel/bandwidth/extension index from `cfg80211_chan_def`, reads RX gain, programs txpower and delay, sets band/bandwidth, configures ext CCA, sends MCU channel/gain commands, sets antenna, runs initial calibrations unless scanning/silent, initializes AGC, sets temp compensation defaults, and schedules calibration work. Periodic calibration locks the device, runs channel/TSSI/temp/gain updates, and reschedules.

## Dependencies
Depends on shared PHY helpers, mt76x2 EEPROM/M MCU helpers, shared MCU calibrate/radio-state commands, DFS channel silence semantics, mac80211 work scheduling, and register definitions.

## Integration Points
Called by PCI channel set and mac80211 start. Its outputs feed MAC protection/EDCCA/DFS behavior and regulatory txpower limits.

## Risks
DFS silent channels deliberately skip calibrations. Channel-width math and ext CCA mapping are error-prone for 40/80 MHz. Temperature compensation divides by EEPROM slopes; invalid EEPROM fields must be rejected by helper paths.

## Test/Build Signals
Build requires mt76x2 common PHY helper prototypes and MCU/EEPROM symbols. Runtime signals include successful channel switches, calibration work cadence, correct antenna behavior, stable RSSI/TX power, and radio-on success.
