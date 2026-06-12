# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/usb_init.c

## Purpose
This file performs MT76x2U device bring-up and teardown. It powers WLAN/RF blocks, reads EEPROM over vendor registers, loads firmware through the MCU path, initializes DMA/MAC tables, registers the device with mac80211, and provides cleanup helpers.

## Important APIs/data structures
- `mt76x2u_init_dma()` enables USB bulk TX/RX DMA and disables RX bulk aggregation so each RX URB carries one frame.
- `mt76x2u_power_on()`, `mt76x2u_power_on_rf()`, and `mt76x2u_power_on_rf_patch()` sequence WLAN MTCMOS and RF units.
- `mt76x2u_init_eeprom()` allocates `dev->mt76.eeprom.data` and copies `MT7612U_EEPROM_SIZE` from EEPROM vendor space.
- `mt76x2u_init_hardware()` resets WLAN, powers on, loads firmware, initializes MCU/MAC/DMA state, clears WCID/key tables, and stops MAC before returning.
- `mt76x2u_register_device()` initializes software state, queues, hardware, VHT capability, mac80211 registration, debugfs, and TX power tables.
- `mt76x2u_stop_hw()` and `mt76x2u_cleanup()` cancel work, stop MAC/radio, and deinitialize USB queues.

## Control flow
Registration initializes delayed calibration work and the common MT76x02 device, loads EEPROM, allocates MCU response storage, allocates USB queues, then calls hardware initialization. Hardware initialization performs reset/power-on, waits for MAC readiness, loads firmware, waits for DMA idle and MAC readiness again, enables USB DMA, starts MCU/radio, resets MAC, installs EEPROM MAC address, clears WCID/key tables, loads RF/BBP CR data, programs RX/TX paths, and returns with the MAC stopped. After registration, VHT is disabled for one ASIC revision and mac80211 is registered.

## Dependencies
It includes `linux/delay.h`, `mt76x2u.h`, `eeprom.h`, `../mt76x02_phy.h`, and `../mt76x02_usb.h`. It depends on register constants under vendor CFG/EEPROM spaces, common MT76x02 helpers for EEPROM parsing, MAC/key/WCID setup, beacon config, RX/TX idle waits, and USB queue allocation.

## Integration points
`usb.c` calls `mt76x2u_register_device()` from probe and `mt76x2u_init_hardware()` during resume. Runtime operations call `mt76x2u_stop_hw()` and `mt76x2u_cleanup()` during stop, resume failure, and disconnect. The file ties together firmware loading from `usb_mcu.c`, MAC reset/stop from `usb_mac.c`, and calibration work from `usb_phy.c`.

## Risks
Power-on and RF patch sequencing uses fixed sleeps and undocumented registers; ordering regressions can make hardware intermittently unavailable. EEPROM reads assume 32-bit aligned chunks and valid data; invalid EEPROM later affects MAC address, RF path, and power limits. Error paths after queue allocation rely on `mt76x2u_cleanup()`, so cleanup must tolerate partially initialized hardware.

## Test/build signals
Build should resolve all MT76x2U init symbols and USB/common helper calls. Runtime signals include successful firmware load, no MAC wait timeouts, valid EEPROM/MAC address, working TX/RX after registration, correct VHT disablement for revision `0x76320044`, and clean cleanup on failed initialization or unplug.
