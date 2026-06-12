# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/pci_init.c

## Purpose
MT76x2 PCIe hardware initialization, reset, power-on, registration, resume, stop, and cleanup implementation.

## Important APIs/Data Structures
Important APIs are `mt76x2_mac_reset`, `mt76x2_resume_device`, `mt76x2_stop_hardware`, `mt76x2_cleanup`, and `mt76x2_register_device`. Internal helpers initialize PBF, fix crystal trim, power RF units, power WLAN MTCMOS, and initialize hardware.

## Control Flow
Hardware init disables DMA, resets WLAN, powers RF, loads EEPROM, hard-resets MAC, saves RX filter, initializes DMA, starts MAC, initializes MCU firmware, then stops MAC until mac80211 start. Registration initializes calibration work, common device state, hardware, MAC address list, mac80211 registration, debugfs, and channel txpower. Cleanup disables tasklets, stops hardware, cleans DMA, and cleans MCU.

## Dependencies
Depends on shared MMIO DMA/MAC/MCU/beacon helpers, mt76x2 EEPROM/PHY/MCU/init helpers, register tables, tasklets/work, and mt76 device registration APIs.

## Integration Points
Called by PCI probe/remove/resume and mac80211 start/stop paths. It is the main bridge from bus-level probe to fully registered mt76/mac80211 device.

## Risks
Power/reset ordering is critical and hardware-specific. Hard reset clears WCID/key/status state; soft reset preserves some state. Failing after mac80211 registration requires careful stop cleanup.

## Test/Build Signals
Build requires all mt76x2 common and PCI helper objects. Runtime signals include successful EEPROM validation, DMA init, firmware load, mac80211 registration, debugfs creation, and clean cleanup on remove.
