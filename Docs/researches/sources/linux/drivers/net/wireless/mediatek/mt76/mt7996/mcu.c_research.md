# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/mcu.c

## Purpose

`mcu.c` is the MT7996-family firmware control plane. It translates mac80211/mt76 state into firmware messages, handles firmware bootstrap, and consumes asynchronous MCU events. It supports MT7996, MT7992, and MT7990 variants through firmware-name selection, variant checks, and conditional WA/DSP handling.

The file owns the high-level firmware protocol for BSS setup, station records, rate control, BA sessions, beacon offload, channel/RDD/DFS configuration, thermal control, EEPROM/efuse exchange, RRO, SER recovery, header translation, TX power SKU upload, TWT, spatial reuse, and debug/log commands.

## Important APIs/Data Structures

- `mt7996_mcu_init()` installs `mt76_mcu_ops` with MT7996-specific send and response parsing, then calls firmware initialization.
- `mt7996_mcu_send_message()` builds legacy or UNI MCU TX descriptors, selects WM/WA/FWDL queues, assigns message sequence numbers, and requests ACKs when needed.
- `mt7996_mcu_parse_response()` validates sequence numbers, extracts patch semaphore status or UNI event status, and schedules reset work on timeout.
- `mt7996_mcu_rx_event()` dispatches solicited responses to mt76 and handles unsolicited legacy/UNI events locally.
- `mt7996_mcu_add_bss_info()`, `mt7996_mcu_add_sta()`, `mt7996_mcu_add_rate_ctrl()`, `mt7996_mcu_add_key()`, and `mt7996_mcu_add_beacon()` are the central mac80211-to-firmware object update APIs.
- Firmware structures local to this file include `mt7996_patch_hdr`, `mt7996_patch_sec`, `mt7996_fw_trailer`, and `mt7996_fw_region`.
- It uses TLV structures from `mcu.h` and shared Connac helpers from `../mt76_connac_mcu.h`, especially `struct tlv`, BSS TLVs, STA record TLVs, and firmware download helpers.
- The `fw_name()` macro selects ROM patch, WM, WA, and DSP firmware paths based on chip ID and `dev->var.type`.

## Control Flow

Firmware initialization starts in `mt7996_mcu_init_firmware()`. The driver forces normal mode, takes driver ownership for band 0 and optionally band 1, then calls `mt7996_load_firmware()`. That function waits for download state, optionally restarts the firmware, loads the ROM patch, downloads WM firmware, and for devices with WA support downloads DSP then WA firmware. After the target ready state is observed, it cleans the firmware download queue.

Runtime MCU sends flow through `mt76_mcu_send_msg()` or `mt76_mcu_skb_send_msg()` into `mt7996_mcu_send_message()`. That function prepends either a Connac2 legacy descriptor or UNI descriptor, chooses `MT_MCUQ_FWDL`, `MT_MCUQ_WM`, or `MT_MCUQ_WA`, writes command metadata, and submits the raw skb. Responses are parsed by `mt7996_mcu_parse_response()`, which checks sequence matching and returns protocol status.

BSS setup uses `__mt7996_mcu_alloc_bss_req()` to prepend `struct bss_req_hdr`, then appends ordered TLVs. `mt7996_mcu_add_bss_info()` sends basic, security, RF channel, multicast/broadcast rate, RA, TX command, IFS timing, HE, MLD, and MBSSID TLVs depending on interface type and enable state.

Station setup uses `__mt76_connac_mcu_alloc_sta_req()` and ordered STA record TLVs. `mt7996_mcu_add_sta()` always sends basic, header translation, and TX-processing records for connected states, then adds HT/VHT/HE/EHT, AMSDU, UAPSD, BF/BFEE, MURU, and MLO records when supported.

Events enter through `mt7996_mcu_rx_event()`. UNI unsolicited events are routed to firmware log, IE countdown completion, radar detection, all-station statistics/rates, or WED RRO session handling. Legacy unsolicited events still handle WA logs and thermal notifications.

## Dependencies

- Includes local `mt7996.h`, `mcu.h`, `mac.h`, and `eeprom.h`.
- Relies heavily on mt76 MCU, DMA, firmware download, and wcid APIs: `mt76_mcu_send_msg()`, `mt76_mcu_skb_send_msg()`, `mt76_mcu_send_and_get_msg()`, `mt76_tx_queue_skb_raw()`, `mt76_wcid_ptr()`, and Connac MCU TLV helpers.
- Uses mac80211/cfg80211 structures and helpers for VIFs, link stations, channel definitions, beacon templates, DFS/radar events, TWT, EMLSR, HE/EHT/VHT/HT capability interpretation, and interface iteration.
- Uses register helpers exposed through `mt76_rr()`, `mt76_wr()`, and `mt76_rmw_field()`, which are backed by `mmio.c` in this subset.
- Depends on firmware files and EEPROM constants declared in `mt7996.h`.

## Integration Points

- Probe and registration code call `mt7996_mcu_init_firmware()`/`mt7996_mcu_init()` during device bring-up, and `mt7996_mcu_exit()` on teardown.
- mac80211 operations in other driver files call the exported APIs declared in `mt7996.h` to update BSS, STA, keys, beacons, channels, TX queues, protection, thermal state, RDD, and TX power.
- `mmio.c` reset/WED paths call `mt7996_mcu_set_ser()` to ask firmware for recovery.
- RRO/RSS/WED and NPU paths depend on MCU RRO commands and events to keep BA session state synchronized.
- Debugfs/logging code integrates through firmware log enablement and `mt7996_debugfs_rx_log()`.

## Risks

- TLV ordering is firmware-sensitive; `mt7996_mcu_add_bss_info()` and `mt7996_mcu_add_sta()` contain comments that some tags must come first or follow dependency order.
- Timeout handling in `mt7996_mcu_parse_response()` sets reset state and schedules recovery; false timeouts or sequence mismatches can trigger disruptive resets.
- Many request structures are packed binary firmware ABI contracts. Size, endian, alignment, and tag mistakes can silently break firmware behavior.
- RCU-protected link, station, and vif objects are used in multi-link paths. Missing link checks usually return `-ENODEV`, but races can drop updates.
- Firmware variant selection is broad; wrong `dev->var.type`, WA availability, or chip check can request the wrong blob or send unsupported commands.
- EEPROM/efuse calibration copy logic has chip- and band-specific offset tables, so variant errors can corrupt calibration data uploaded to firmware.
- Beacon offload and in-band discovery reject oversize frames; callers must handle `-EINVAL` and ensure templates are present.

## Test/Build Signals

- Compile coverage should include `CONFIG_MT7996E`, mac80211 MLO support, and firmware/WA variants for MT7996, MT7992, and MT7990.
- Important build signals are packed-struct warnings, enum/tag definition drift against `mcu.h`, and undefined Connac/mac80211 helper symbols.
- Runtime smoke signals include successful ROM patch/WM/WA/DSP firmware version logs, `Firmware init done`, no MCU timeout messages, and no repeated SER resets.
- Functional signals include successful AP/STA association, beacon offload, key installation, rate updates, DFS radar handling, temperature reads/throttling, EEPROM read/write paths, and RRO BA session events.
- Negative-path tests should exercise missing firmware, MCU timeout recovery, invalid link IDs, oversized beacon/in-band discovery frames, unsupported cipher handling, and no-WA MT7990 command paths.
