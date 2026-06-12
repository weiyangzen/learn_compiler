# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/init.c

## Purpose
This file initializes common mt7615 device and PHY state after allocation. It sets up hwmon thermal reporting, base PHY/MAC registers, firmware-offload capability exposure, interface combinations, transmit power, regulatory callbacks, wiphy capabilities, register remapping, LED behavior, optional secondary PHY registration for DBDC, workqueues/timers/waitqueues, and testmode hooks.

## Important APIs/Data Structures
Exported APIs include `mt7615_thermal_init()`, `mt7615_wait_for_mcu_init()`, `mt7615_init_txpower()`, `mt7615_init_work()`, `mt7615_reg_map()`, `mt7615_led_set_blink()`, `mt7615_led_set_brightness()`, `mt7615_register_ext_phy()`, `mt7615_unregister_ext_phy()`, and `mt7615_init_device()`.

Important static structures include the hwmon `temp1_input` attribute group and mac80211 interface limits/combinations with DFS radar-detection widths for non-MT7663 devices.

## Control Flow
`mt7615_init_device()` wires `dev->phy` to the primary mt76 PHY, initializes PM work, MAC work, scan work, coredump work, ROC work/timer, queues, waitqueues, default PM timeout, wiphy capabilities, and DBDC-disabled antenna state.

`mt7615_init_work()` runs after MCU setup to send EEPROM to firmware, initialize MAC/PHY registers, clear WTBL state, and adjust offload-dependent mac80211 feature support. `mt7615_wait_for_mcu_init()` flushes MCU work and returns the MCU running bit.

`mt7615_init_txpower()` loops over supported-band channels, computes EEPROM target power and path delta, applies regulatory/rate limits, and fills `chan->max_power` and `orig_mpwr`. The regulatory notifier refreshes tx power, starts DFS radar detector on radar channels, and updates firmware channel-domain/rate-power data when offload firmware is active.

`mt7615_register_ext_phy()` enables DBDC capabilities, allocates a secondary mt76 PHY, initializes work/timers, derives a local MAC address, restricts it to 5 GHz, shares TX queues, installs LED callbacks, and registers it with mac80211. Unregister reverses the secondary PHY and DBDC capability state.

## Dependencies
The file depends on hwmon, mac80211/cfg80211, LED class devices, mt76 EEPROM/PHY helpers, Connac MCU helpers, and local `mac.h`, `mcu.h`, and `eeprom.h`. It uses register definitions for TMAC, AGG, DMA, RMAC, MIB, LED, and remap windows.

## Integration Points
Probe/init code calls `mt7615_init_device()` before registration and `mt7615_init_work()` after MCU readiness. mac80211 consumes wiphy settings, interface combinations, callbacks, and capability flags. Runtime channel/regulatory paths call tx-power setup and DFS initialization. LED class callbacks use the remap helper to write LED registers. Debugfs DBDC control invokes secondary PHY registration/unregistration.

## Risks
Feature exposure depends on firmware-offload mode; advertising unsupported scan/ROC/rekey capabilities would break mac80211 behavior. Secondary PHY registration is only valid before the primary PHY is running and only on MT7615; violating that returns errors. Register remapping writes the remap register twice, so callers must serialize MMIO access through existing mutex/PM conventions. Tx-power computation depends on EEPROM validity and regulatory limit integration.

## Test/Build Signals
Build signals include successful compilation with and without HWMON, LEDs, NL80211 testmode, and MT7622 support. Runtime signals include hwmon temperature reads, correct wiphy feature flags, valid tx-power limits after regulatory changes, MAC/PHY initialization without WTBL update timeouts, working LED blink/brightness, and successful DBDC secondary PHY registration when supported.
