# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/mcu.c

## Purpose
This file implements mt7615-family MCU messaging, firmware download, firmware event handling, power-control handoff, device/BSS/station firmware records, beacon offload, EEPROM upload, WMM/DBDC/DFS commands, channel/tx-power configuration, temperature queries, calibration application, RX header translation blacklist, BSS power management, remain-on-channel commands, and protection settings.

## Important APIs/Data Structures
Public APIs include `mt7615_mcu_fill_msg()`, `mt7615_mcu_parse_response()`, `mt7615_rf_rr()`, `mt7615_rf_wr()`, `mt7622_trigger_hif_int()`, `mt7615_mcu_rx_event()`, `mt7615_mcu_restart()`, `mt7615_mcu_fw_log_2_host()`, `__mt7663_load_firmware()`, `mt7615_mcu_init()`, `mt7615_mcu_exit()`, `mt7615_mcu_set_eeprom()`, `mt7615_mcu_set_wmm()`, `mt7615_mcu_set_dbdc()`, DFS threshold/pattern setters, `mt7615_mcu_set_chan_info()`, `mt7615_mcu_get_temperature()`, `mt7615_mcu_set_test_param()`, `mt7615_mcu_set_sku_en()`, DCOC/DPD application, RX header translation blacklist setup, BSS PM, ROC, and protection configuration.

Important local structures include firmware patch headers, firmware trailers, MT7663 firmware buffers, MCU TXD/RXD request layouts, and many packed request structures for specific firmware commands.

## Control Flow
MCU send flow starts in `mt7615_mcu_fill_msg()`, which prepends either a legacy or UNI MCU TX descriptor, assigns a nonzero sequence, chooses command or firmware-download queue, and fills command IDs/query flags. `mt7615_mcu_parse_response()` matches sequence numbers and extracts return values for special commands such as patch semaphore, thermal control, RF register access, UNI updates, suspend, and CE register reads.

Firmware initialization sets mt76 MCU ops, gets driver PM control, chooses a firmware path by chip ID, downloads ROM patch and RAM firmware regions, waits for firmware ready state, cleans the FWDL queue, marks MCU running, optionally applies calibration cache, and disables firmware log-to-host by default. MT7615 loads N9 and CR4 images; MT7622 loads a variant patch/N9 and handles TX scheduler bypass; MT7663 uses its own offload/normal firmware selection path controlled by `prefer_offload_fw`.

Event flow classifies unsolicited thermal, log, assert dump, PM sync, beacon loss, scan, coredump, ROC, and zero-sequence events for local handling; other events are delivered to the mt76 MCU response queue. Configuration helpers build packed command payloads and send them through `mt76_mcu_send_msg()` or `mt76_mcu_skb_send_msg()`.

Channel flow computes channel bandwidth, stream count, RX chain mask, DFS/scan switch reason, band index, center channels, and tx-power SKU table before issuing channel switch or RX path commands. Calibration flow maps current frequencies to EEPROM DCOC/DPD indexes and sends stored calibration blobs or runtime-calibration requests, including second-frequency handling for 80+80/160 MHz.

## Dependencies
The file depends on Linux firmware loading, local `mt7615.h`, `mcu.h`, `mac.h`, and `eeprom.h`, mt76 MCU messaging helpers, Connac firmware download and PM helpers, mac80211 beacon/scan/channel data, cfg80211 regulatory helpers, EEPROM calibration layout, and TX descriptor generation from `mac.c`.

## Integration Points
Initialization and teardown paths call `mt7615_mcu_init()` and `mt7615_mcu_exit()`. `main.c` invokes MCU helpers for interface, BSS, STA, key/BA, channel, WMM, scan, ROC, PM, protection, and suspend/resume behavior. `init.c` sends EEPROM and offload capability setup. `mac.c` forwards MCU events, uses DFS commands, and calls BSS PM/beacon filter helpers. `debugfs.c` toggles firmware logs and sends radar test patterns.

## Risks
Firmware ABI payloads are packed and command-specific; field order, endianness, and length must exactly match firmware expectations. Firmware loading is chip-specific and state-machine-dependent, so wrong firmware names, patch addresses, or ready-state polling can brick initialization. Sequence handling returns `-EAGAIN` for mismatched responses, so callers rely on mt76 response routing. Calibration frequency-index tables are sparse; unsupported frequencies intentionally fall back to runtime calibration. Offload firmware changes available mac80211 capabilities and power-management behavior.

## Test/Build Signals
Build signals include successful packed-structure compilation and resolved exports across common and transport objects. Runtime signals include firmware version/build logs, MCU running bit set, successful EEPROM upload, working thermal reads, valid RF register debugfs access, successful channel switches, tx-power SKU application, DCOC/DPD command success when flags are set, scan/ROC events delivered, coredump/assert events handled, and clean MCU restart/firmware-control handoff during unload.
