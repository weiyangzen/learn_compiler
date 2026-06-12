# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/mcu.c

## Purpose
This file is the MT7925 firmware command and event layer. It parses MCU responses, builds command descriptors, handles unsolicited MCU events, loads firmware-related capability/regulatory data, manages BSS/STA/scan/ROC/PM/offload/txpower commands, and provides firmware control helpers used by MAC, init, debugfs, and mac80211 operations.

## Important APIs and Data Structures
- Response and register access: `mt7925_mcu_parse_response()` and `mt7925_mcu_regval()`.
- Firmware/event path: `mt7925_mcu_rx_event()`, unsolicited event handlers for HIF control, firmware logs, ROC, scan done, TX done, beacon loss, RSSI monitor, and coredump.
- Firmware startup: `mt7925_run_firmware()`, `mt7925_mcu_get_nic_capability()`, `mt7925_load_clc()`, and `mt7925_mcu_fw_log_2_host()`.
- PM/WoW/offload: suspend iterators, WoW control/pattern builders, ARP/NS offload, deep sleep, thermal protection, beacon filter, BSS PM, and RSSI monitor.
- Station and key commands: `mt7925_mcu_sta_update()`, `mt7925_mcu_add_key()`, BA setup, header translation, HT/VHT/HE/EHT/MLO station TLVs.
- BSS/channel commands: `mt7925_mcu_add_bss_info()`, `mt7925_mcu_set_chctx()`, `mt7925_mcu_set_eht_pp()`, timing, BSS basic/security/rate/MLD/QoS/HE/color/RLM TLVs.
- Scan and regulatory commands: `mt7925_mcu_hw_scan()`, scheduled scan request/enable, cancel scan, channel domain, CLC power-limit upload, and rate TX power.
- ROC and radio commands: single-link and MLO ROC acquire/abort, DBDC, RTS threshold, radio enable, rfkill pin status, sniffer, and RX filter.
- `mt7925_mcu_fill_message()` constructs normal and UNI MCU TX descriptors and sets sequence/ACK policy.

## Control Flow
MCU receive dispatch starts in `mt7925_mcu_rx_event()`. Unsolicited events are decoded by event ID; scan events are queued to `scan_work`, coredump events mark `fw_assert` and feed connac coredump collection, ROC grants set `roc_grant` and arm the ROC timer, and TX done events call back into MAC TX status handling. Solicited responses are routed through the mt76 MCU response queue and parsed by `mt7925_mcu_parse_response()`.

Firmware startup loads firmware through shared mt792x code, queries NIC capabilities, loads channel-limit CLC data from firmware regions, initializes regulatory data, marks MCU running, and enables firmware logs. Hardware init later programs EEPROM buffer mode and MAC state.

Command builders allocate skb buffers, prepend small fixed headers, append typed TLVs with little-endian fields, and send with `mt76_mcu_skb_send_msg()` or `mt76_mcu_send_msg()`. The BSS and STA paths are especially TLV-heavy and must put basic TLVs before dependent TLVs when firmware requires it.

## Dependencies
The file depends on mt76 MCU messaging, shared connac MCU TLV helpers, MT7925 structures from `mcu.h`, MT7925 MAC callbacks, regulatory/CLC helpers, Linux firmware loading, cfg80211/mac80211 structures, PM/WoW definitions, and transport-specific bus checks.

## Integration Points
`debugfs.c` uses register, firmware-log, txpower, and chip-config helpers. `init.c` uses firmware, EEPROM, thermal, and deep-sleep helpers. `main.c` maps mac80211 operations to these firmware commands. `mac.c` forwards MCU RX events here and consumes TX done callbacks. Bus code installs `mt7925_mcu_fill_message` and `mt7925_mcu_parse_response` through mt76 MCU ops.

## Risks
- TLV lengths, order, and command IDs are firmware ABI; small layout changes can break association, scan, or power control.
- Several operations depend on link-aware MLO state and assume matching `link_id`, `bss_idx`, and WCID mappings.
- Firmware timeout in `mt7925_mcu_parse_response()` triggers `mt792x_reset()`, so benign delays can escalate to full reset.
- Scan/scheduled-scan active flags must be cleared on send failure and completion, or mac80211 may think scans are stuck.
- CLC parsing trusts firmware trailer layout and must guard region lengths carefully.
- TX power batching and channel lists are fixed tables that must stay aligned with regulatory expectations.

## Test and Build Signals
Build signals include exported MCU helpers resolving for common and bus modules. Runtime signals include successful firmware boot and NIC capability parsing, association with BSS/STA TLVs, key installation, scan/scheduled-scan completion, ROC grant and timeout behavior, beacon-loss/RSSI notifications, debugfs register/txpower queries, suspend/WoW programming, txpower/SAR updates, and coredump/reset after firmware assert.
