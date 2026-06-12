# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/init.c

## Purpose
This file registers and initializes the MT7925 common device. It handles hardware init retry, MAC base init, asynchronous device registration work, hwmon temperature exposure, workqueue setup, mac80211 capability setup, and initial PM defaults.

## Important APIs and Data Structures
- `mt7925_mac_init()` configures RX length, hardware deaggregation, clears WTBL admission counters, initializes bands, populates fixed basic rates, and clears alpha2.
- `__mt7925_init_hardware()` runs MCU init, EEPROM override, firmware EEPROM setup, and MAC init.
- `mt7925_init_hardware()` retries hardware init with `mt792x_init_reset()` up to `MT792x_MCU_INIT_RETRY_COUNT`.
- `mt7925_init_work()` performs deferred registration: stream caps, HE/EHT caps, MAC address list, MLO caps, `mt76_register_device`, debugfs, thermal, thermal protection, and deep sleep.
- `mt7925_register_device()` initializes device/phy pointers, work items, queues, PM defaults, wcid table, wiphy, regulatory notifier, HT/VHT caps, antennas, and queues `init_work`.
- `mt7925_thermal_temp_show()` and `mt7925_thermal_init()` expose firmware temperature via hwmon.

## Control Flow
Bus-specific probe calls `mt7925_register_device()`, which sets up host-side state synchronously and queues `init_work` on `system_percpu_wq`. The work item then performs firmware-facing hardware initialization and only registers the mac80211 device after hardware init and capability setup succeed.

MAC init writes low-level registers and WTBL state after firmware/EEPROM are ready. Thermal setup is optional when hwmon is unreachable but treated as fatal if registration itself fails.

## Dependencies
The file depends on mt76 core registration, mt792x shared helpers, MT7925 MAC and MCU helpers, regulatory code, Linux hwmon/thermal frameworks, firmware support, and mac80211 capability structures.

## Integration Points
PCIe and USB MT7925 bus drivers call `mt7925_register_device`. `main.c` provides the work functions registered here, including scan, reset, MLO PM, ROC, CSA, and IPv6 offload work. `debugfs.c` and `mcu.c` are invoked during deferred init.

## Risks
- Registration is asynchronous; bus probe can return before hardware init and mac80211 registration complete.
- Init failure in `mt7925_init_work()` logs and returns but leaves partially initialized host structures owned by the bus device.
- PM defaults differ for USB and non-USB; changing the condition can affect suspend/idle behavior.
- Basic rate table initialization assumes `mt76_rates` layout and fixed table indices remain compatible with firmware.

## Test and Build Signals
Build signals are successful common object linking and exported `mt7925_register_device`/`mt7925_mac_init`. Runtime signals include successful deferred registration, debugfs creation, hwmon temp reading, thermal protection enable, mac80211 phy appearance, and stable retry behavior when firmware init fails once.
