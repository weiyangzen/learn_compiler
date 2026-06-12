# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/mcu.c

## Purpose

This file implements the MT7915 firmware/MCU command layer. It selects firmware images, initializes MCU ownership and runtime features, parses MCU responses and unsolicited events, and builds the TLV command payloads used for BSS, station, beacon, rate control, channel, radar, calibration, EEPROM, power, thermal, spatial reuse, TWT, WED, debug, and RF register operations.

## Important APIs/Data Structures

- `mt7915_mcu_init()` installs `struct mt76_mcu_ops` with MT7915-specific send, response-parse, timeout, and message-preparation behavior before calling firmware initialization.
- `mt7915_mcu_init_firmware()` and `mt7915_load_firmware()` manage driver ownership, firmware restart/download, patch/RAM loading, firmware log routing, WTBL clearing, MWDS/MURU/RX-airtime/RED setup, and WED-dependent capability commands.
- `mt7915_mcu_rx_event()` classifies MCU RX packets as unsolicited events or command responses. Thermal, firmware log, assert dump, PS sync, BCC, zero-sequence events, and WA TX stats receive special handling.
- BSS and STA programming APIs include `mt7915_mcu_add_bss_info()`, `mt7915_mcu_add_dev_info()`, `mt7915_mcu_add_sta()`, `mt7915_mcu_add_rate_ctrl()`, `mt7915_mcu_add_tx_ba()`, and `mt7915_mcu_add_rx_ba()`.
- Beacon/offload APIs include `mt7915_mcu_add_beacon()` and `mt7915_mcu_add_inband_discov()`, which embed TXWI plus beacon, FILS discovery, or unsolicited probe-response templates in nested BSS offload TLVs.
- Operational control APIs include channel info, MAC enable/header translation, EDCA/TX, radar thresholds, background RDD, EEPROM/EFUSE, group/DPD calibration, MIB/temperature queries, txpower SKU/frame limits, SER, TXBF, OBSS SPR, TWT agreements, WED WA stats, and RF register access.

## Control Flow

- MCU command sending flows through `mt7915_mcu_send_message()`. Firmware download commands use `MT_MCUQ_FWDL`; after `MT76_STATE_MCU_RUNNING`, normal commands use the WA queue; before that they use the WM queue. `mt7915_mcu_set_timeout()` adjusts response timeouts for slower command classes.
- Response parsing in `mt7915_mcu_parse_response()` handles timeouts by marking MCU reset state, queueing reset work, and waking waiters. It accepts matching sequence numbers, with a WA TX-stat exception, then strips RX headers and returns command-specific status values.
- Unsolicited events dispatch through `mt7915_mcu_rx_ext_event()`: CSA and BCC notifications finish mac80211 CSA/color-change workflows, thermal notifications update per-PHY throttle state, RDD reports notify radar detection, and firmware logs go to debugfs or wiphy logging.
- BSS setup builds a STA request skb, optionally configures MUAR for repeater BSSID entries, emits OMAC/basic/radio-channel/BMC-rate/rate-adaptation/HW-AMSDU/HE/ext-BSS TLVs, and sends `MCU_EXT_CMD(BSS_INFO_UPDATE)`.
- STA setup constructs ordered STA_REC TLVs. Basic info is always emitted; connected stations receive BF/HT/VHT/UAPSD, WTBL, AMSDU, HE, MURU, BFee, group assignment, and WED update TLVs before `STA_REC_UPDATE`. Comments explicitly call out firmware dependency on TLV order.
- Rate-control changes first update the firmware RA TLV and, if needed, HE station TLV, then apply fixed-rate/GI/HE-LTF/SPE overrides. For fixed GI, the file also updates WTBL registers directly because firmware TXCMD updates alone do not reflect the actual hardware rate state.
- Firmware initialization gets host ownership per band, loads patch and WM/WA images selected by chip/adie macros, waits for firmware-ready state, turns on MCU running state, disables firmware logs by default, clears WTBL, configures WA capabilities/MWDS/MURU/RX-airtime, and enables RED only when WED is active.

## Dependencies

- `mt7915.h`, `mcu.h`, `mac.h`, and `eeprom.h` provide driver state, firmware command structures, MAC/WTBL helpers, SKU/calibration layout, and EEPROM accessors.
- mt76 connac helpers provide generic TLV builders and commands such as BSS basic/OMAC/ext TLVs, STA basic/BA/UAPSD/WTBL helpers, firmware patch/RAM loading, RDD commands, WTBL clearing, and MCU message transport.
- mac80211/cfg80211 types supply VIF, STA, link capabilities, channel definitions, beacon templates, mutable offsets, bitrate masks, OBSS PD data, DFS region, and station rate reporting.
- Linux kernel facilities include skb allocation, module parameters, endian helpers, RCU, workqueue reset triggering through mt76 state, and firmware request/load paths hidden in mt76 connac helpers.
- Optional WED paths depend on `CONFIG_NET_MEDIATEK_SOC_WED` and use WED WO commands or WA parameter queries for offloaded statistics and token/RED behavior.

## Integration Points

- `main.c` is the largest consumer of these exported MCU APIs for start/stop, interface add/remove, BSS changes, station state, channel changes, txpower, radar, statistics, and TWT.
- `mmio.c` and `pci.c` depend on `mt7915_mcu_init()` during device registration and use `mt7915_mcu_set_ser()` for WED reset recovery.
- Firmware files are selected from constants in `mt7915.h` using `fw_name()` and `fw_name_var()`, covering MT7915, MT7916, MT7981, and MT7986/MT7975 variants.
- Debugfs integration appears through firmware log routing: MCU log events can be consumed by `mt7915_debugfs_rx_log()` / `mt7915_debugfs_rx_fw_monitor()` or printed through `wiphy_info()`.
- Calibration and EEPROM integration uses `dev->mt76.eeprom.data`, `dev->cal`, pre-calibration offsets, and chip-specific DPD frequency tables.

## Risks

- The file encodes a firmware ABI through packed structs, TLV tags, nested TLV lengths, endian conversions, and command IDs. Field-size, alignment, or ordering mistakes can silently corrupt firmware state.
- `mt7915_mcu_add_sta()` depends on documented TLV ordering. Reordering or conditionally skipping the wrong TLV can break beamforming, WTBL setup, HE rate control, MURU, or WED offload.
- Timeout handling triggers reset work and state bits. New command paths with incorrect wait/no-wait behavior or timeout class can produce false recovery or blocked operations.
- Beacon and in-band discovery paths copy mac80211-generated skb content into firmware offload buffers with strict maximum sizes; length accounting and mutable-offset handling are sensitive.
- Chip-variant handling is broad: MT7915, MT7916, MT7981, MT7986, and ADIE/SKU differences affect firmware names, register semantics, WTBL size, DPD tables, WED stats formats, txpower tables, and radar band mapping.
- Several query responses are clear-on-read or accumulated, such as MURU stats and WED WA TX stats. Polling changes can alter user-visible counters.

## Test/Build Signals

- Build signal: packed command structures and exported prototypes must match `mt7915.h` and `mcu.h`; config guards around WED must compile both enabled and disabled.
- Firmware-load signal: successful probe should log firmware init completion, set `MT76_STATE_MCU_RUNNING`, and load the correct ROM patch, WM, and WA firmware for the detected chip.
- MCU-transport signal: command timeouts should produce a reset path, while normal commands should receive sequence-matched responses without `-EAGAIN` loops.
- Functional signal: AP start, STA association, channel switch, beacon updates, fixed-rate masks, SAR/txpower changes, thermal controls, DFS radar, and OBSS/TWT operations each exercise separate TLV families.
- Counter signal: ethtool/station statistics should reflect MIB, RX-rate, MURU, and WED WA stat queries without malformed skb responses or WCID mismatches.
