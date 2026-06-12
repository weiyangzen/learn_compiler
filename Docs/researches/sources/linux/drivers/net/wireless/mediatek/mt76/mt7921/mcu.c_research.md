# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/mcu.c

## Purpose
This file implements MT7921 firmware communication above the bus transport: response parsing, unsolicited event dispatch, firmware loading post-steps, EEPROM/CLC handling, NIC capability parsing, channel/ROC commands, EDCA, BSS/STA power records, beacon offload, sniffer mode, temperature, rfkill pin control, RX filter, and RSSI monitor commands.

## Important APIs/data structures
Public functions include `mt7921_mcu_parse_response()`, `mt7921_mcu_rx_event()`, `mt7921_mcu_uni_tx_ba()`, `mt7921_mcu_uni_rx_ba()`, `mt7921_mcu_fw_log_2_host()`, `mt7921_run_firmware()`, `mt7921_mcu_radio_led_ctrl()`, `mt7921_mcu_set_tx()`, `mt7921_mcu_set_roc()`, `mt7921_mcu_abort_roc()`, `mt7921_mcu_set_chan_info()`, `mt7921_mcu_set_eeprom()`, `mt7921_mcu_uni_bss_ps()`, `mt7921_mcu_set_bss_pm()`, `mt7921_mcu_sta_update()`, `mt7921_mcu_set_beacon_filter()`, `mt7921_get_txpwr_info()`, `mt7921_mcu_set_sniffer()`, `mt7921_mcu_config_sniffer()`, `mt7921_mcu_uni_add_beacon_offload()`, `mt7921_mcu_set_clc()`, `mt7921_mcu_get_temperature()`, `mt7921_mcu_wf_rf_pin_ctrl()`, `mt7921_mcu_set_rxfilter()`, and `mt7921_mcu_set_rssimonitor()`.

## Control flow
Synchronous MCU commands are parsed in `mt7921_mcu_parse_response()`, which handles command-specific payload formats and returns status or queried values. Firmware boot uses `mt792x_load_firmware()`, queries NIC capabilities, loads CLC data from firmware regions, marks MCU running, and enables firmware logs. RX events are split between normal responses and unsolicited events; unsolicited events update ROC grants, scan completion queues, beacon-loss notification, debug logs, coredumps, low-power traces, TX done, and RSSI monitor notifications. Command builders pack small firmware ABI structs and send them through mt76 MCU helpers.

## Dependencies
The file depends on firmware loader APIs, mt76 connac MCU command definitions, mt792x firmware naming/loading helpers, mac80211/cfg80211 channel and VIF data, CLC firmware region format, and tracepoints. It uses `mcu.h` and `mt7921.h` for local payloads and exported structs.

## Integration points
`init.c` calls firmware, EEPROM, MAC, CLC, thermal, and regulatory paths. `main.c` calls channel, BSS, STA, key-adjacent, ROC, sniffer, beacon, PM, SAR/CLC, and RSSI monitor helpers. `mac.c` sends firmware events here and consumes TX done status from it. Bus-specific MCU init files install `mt7921_mcu_parse_response()` into mt76 MCU ops.

## Risks
Firmware ABI packing is the main risk: structure sizes, endian conversions, tags, and command IDs must match firmware. Event routing treats zero sequence and selected event IDs as unsolicited, so mistakes can leak response SKBs or starve waiters. CLC loading parses firmware trailer/regions and has bounds checks, but malformed firmware can disable regulatory data. ROC grant handling arms timers from firmware-provided durations. `mt7921_mcu_set_clc()` falls back to country `"00"` when no rule matches, which affects regulatory limits.

## Test/build signals
Runtime signals include firmware download success, NIC capability parsing, CLC setup, regulatory channel changes, scan/ROC events, beacon-loss notification, coredump collection, TX done reporting, temperature reads, rfkill state reads, AP beacon offload, and RSSI CQM events. Build coverage comes from common MT7921 plus PM/IPv6 optional sections.
