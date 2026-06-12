# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/init.c

## Purpose
This file performs MT7921 common hardware initialization, mac80211 registration, regulatory setup, HE capability setup, thermal/hwmon registration, and common device workqueue/PM structure setup.

## Important APIs/data structures
Public functions include `mt7921_register_device()`, `mt7921_regd_update()`, and `mt7921_mac_init()`. Internal helpers include `mt7921_thermal_init()`, `mt7921_regd_channel_update()`, `mt7921_regd_notifier()`, `__mt7921_init_hardware()`, `mt7921_init_hardware()`, and `mt7921_init_work()`. The hwmon path exposes `temp1_input` using `mt7921_mcu_get_temperature()`.

## Control flow
`mt7921_register_device()` initializes PHY back-pointers, workers, wait queues, PM defaults, headroom, ACPI SAR, WCID state, wiphy capabilities, regulatory notifier, HT/VHT caps, antenna availability, and queues `init_work`. `mt7921_init_work()` retries hardware initialization, sets stream/HE caps, registers the mt76/mac80211 device, creates debugfs, registers hwmon, marks hardware reset support ready, and applies deep sleep. Hardware initialization sets normal firmware mode, initializes MCU/firmware, applies EEPROM override and firmware EEPROM mode, then initializes MAC registers.

## Dependencies
The file depends on mac80211/cfg80211, hwmon, thermal, firmware infrastructure, mt76 connac helpers, `mt7921_mcu_set_eeprom()`, `mt7921_mcu_set_clc()`, `mt7921_set_tx_sar_pwr()`, `mt7921_init_debugfs()`, and register definitions in `regs.h`. Regulatory handling also consumes device-tree power-limit nodes through mt76 helpers.

## Integration points
Bus probes call `mt7921_register_device()` after transport setup. `mt7921_regd_update()` is called by regulatory notifier, resume, and 6 GHz power-type changes to push CLC, channel-domain, and SAR state. `mt7921_mac_init()` is reused during initial boot and PCIe reset recovery. The queued init work decouples bus probe from firmware/mac80211 registration.

## Risks
Initialization is asynchronous; remove paths must cancel `init_work` before freeing the device. Regulatory update disables channels based on CLC and device-tree power-limit data, so malformed data can hide valid channels. Hardware init retries reset the chip, but persistent firmware/EEPROM failures abort registration. HWMON is optional and must handle missing `CONFIG_HWMON`.

## Test/build signals
Signals include successful bus probe followed by mac80211 registration, debugfs and hwmon creation, firmware boot, EEPROM setup, and channel list correctness for 2/5/6 GHz. Tests should cover regulatory changes, CLC availability/fallback, reset retries, and device removal during pending init work.
