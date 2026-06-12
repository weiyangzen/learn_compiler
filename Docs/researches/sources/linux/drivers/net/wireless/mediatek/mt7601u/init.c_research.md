# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/init.c

## Purpose
This file handles MT7601U device allocation, hardware power-up and initialization, MAC start/stop, cleanup, supported-band registration, and mac80211 device registration.

## Important APIs/Data Structures
Important functions include `mt7601u_mac_start`, `mt7601u_mac_stop`, `mt7601u_init_hardware`, `mt7601u_cleanup`, `mt7601u_alloc_device`, and `mt7601u_register_device`. It uses register tables from `initvals.h`, EEPROM data, DMA/MCU/PHY helpers, channel/rate arrays, delayed work, locks, and `struct ieee80211_hw`.

## Control Flow
Hardware init powers on WLAN, waits for ASIC/MCU readiness, resets CSR/BBP, configures USB DMA, initializes MCU command handling, starts DMA, writes MAC/BBP init values, clears WCID/key memory, reads EEPROM, initializes PHY, and sets initial channel/bandwidth paths. Registration reserves WCID 0, sets mac80211 hardware capabilities, initializes 2.4 GHz channels from EEPROM bounds, registers hardware, and creates debugfs.

## Dependencies
Dependencies include MCU, DMA, EEPROM, PHY, MAC, debugfs, mac80211, workqueues, and register definitions.

## Integration Points
USB probe code allocates the device and calls these init/register functions. mac80211 start/stop callbacks call `mt7601u_mac_start` and `mt7601u_mac_stop`; removal calls cleanup.

## Risks
Initialization order is strict: MCU, DMA, register tables, EEPROM, and PHY setup depend on earlier steps. Error paths must unwind DMA/MCU/power state. MAC stop polls multiple hardware queues and can warn if DMA/MAC does not quiesce.

## Test/Build Signals
Runtime signals include successful probe, EEPROM logs, registered 2.4 GHz band, running delayed MAC/calibration work, successful start/stop, and clean cleanup without DMA or MAC timeout warnings.
