# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/init.c

## Purpose
This file performs MT7915-family device registration and high-level hardware/mac80211 initialization. It sets up thermal and hwmon interfaces, LEDs, TX power, regulatory callbacks, wiphy capabilities, MAC defaults, TX beamforming, optional extended PHY, reset helpers, HE/VHT capabilities, and device teardown.

## Important APIs/data structures
- Interface limits/combinations expose AP, station, adhoc, and optional mesh concurrency to mac80211.
- Thermal/hwmon handlers expose temperature, critical/max thresholds, and throttling state through sysfs/hwmon/cooling-device APIs.
- `mt7915_init_txpower()` derives channel max power for all supported bands using EEPROM and regulatory limits.
- `mt7915_init_wiphy()` configures mac80211 hardware properties, interface data sizes, features, cipher support, bands, and callbacks.
- `mt7915_mac_init()` sets MAC/MDP defaults, clears WTBL ADM counters, initializes both bands, and configures LED muxing.
- `mt7915_init_hardware()` initializes DMA, MCU, EEPROM, calibration, and global WCID.
- `mt7915_register_device()` is the main registration entry point; `mt7915_unregister_device()` reverses it.

## Control flow
Registration initializes main PHY pointers, work items, lists, wait queues, and dump mutex, derives DBDC support/band binding, optionally allocates an extended PHY, initializes hardware, initializes wiphy data, registers the main mt76 device, initializes thermal support, registers the extended PHY if present, schedules deferred MCU EEPROM/MAC/TXBF setup, marks recovery ready, initializes debugfs, and registers coredump support. Error paths unwind thermal, mt76 registration, hardware, and optional PHY allocation. Unregister cancels dump work, unregisters extended PHY, coredump, thermal, mt76 device, stops hardware, and frees the device.

## Dependencies
It includes Linux etherdevice, hwmon, OF, and thermal headers plus `mt7915.h`, `mac.h`, `mcu.h`, `coredump.h`, and `eeprom.h`. It depends on mt76 registration APIs, MCU setup/calibration/thermal/beamforming helpers, DMA init/cleanup, EEPROM parsing, mac80211 capability structures, optional HWMON, optional testmode, and MT798x SoC helpers.

## Integration points
PCI/SoC probe code calls `mt7915_register_device()`. DMA setup comes from `dma.c`; EEPROM from `eeprom.c`; MAC/stat/reset behavior from `mac.c`; debugfs from `debugfs.c`; coredump from `coredump.c`; MCU from `mcu.c`. mac80211 receives capabilities and operation tables through mt76 registration.

## Risks
Initialization order is critical: DMA precedes MCU, EEPROM precedes capability and power setup, and global WCID allocation must reserve index 0. Extended PHY error unwinding must avoid leaks and double unregister. Thermal threshold validation prevents invalid max/critical ordering. Capability generation has chip/DBDC/6 GHz/160 MHz branches that can expose unsupported modes if miscomputed.

## Test/build signals
Build should pass with HWMON, thermal, testmode, coredump, and MT798x options in different combinations. Runtime signals include successful registration of one or two PHYs, correct supported bands and HE/VHT capabilities, thermal/hwmon sysfs files, debugfs creation, scheduled init work completion, working TXBF setup, and clean unload/error unwinding.
