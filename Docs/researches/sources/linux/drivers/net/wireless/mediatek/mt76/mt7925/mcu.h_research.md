# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/mcu.h

## Purpose
This header defines the MT7925 firmware ABI used by `mcu.c` and other driver files. It contains MCU event structures, command TLV payloads, cipher mappings, scan/BSS/STA/offload/testmode/ROC/txpower data layouts, max command sizes, and function prototypes for the MT7925 MCU layer.

## Important APIs and Data Structures
- MCU receive/event structures: `struct mt7925_mcu_rxd`, `struct mt7925_mcu_uni_event`, `struct mt7925_mcu_reg_event`, and scan/txpower/test event structures.
- Rate and cipher definitions: `MT_RA_RATE_*` bit masks and `enum connac3_mcu_cipher_type`, with inline `mt7925_mcu_get_cipher()`.
- Scan TLVs: `scan_hdr_tlv`, `scan_req_tlv`, `scan_ssid_tlv`, `scan_bssid_tlv`, `scan_chan_info_tlv`, `scan_ie_tlv`, scheduled scan request/match/enable structures, and `MT7925_RNR_SCAN_MAX_BSSIDS`.
- BSS and STA TLVs: `bss_req_hdr`, `bss_rate_tlv`, `bss_mld_tlv`, `bss_eht_tlv`, `sta_rec_ba_uni`, `sta_rec_eht`, `sta_rec_sec_uni`, `sta_rec_hdr_trans`, `sta_rec_mld`, `sta_rec_eht_mld`, `bss_ifs_time_tlv`, and `bss_rlm_tlv`.
- Size macros: `MT7925_STA_UPDATE_MAX_SIZE` and `MT7925_BSS_UPDATE_MAX_SIZE`.
- Power/offload structures: SKU and TX power limit TLVs, ARP/NS offload, WoW pattern, ROC acquire TLV.
- Testmode structures: command action enums, `union testmode_data`, `union testmode_evt`, `struct uni_cmd_testmode_ctrl`, and `struct mt7925_rftest_cmd`.
- Function prototypes expose scan, BSS, STA, PM, regulatory, channel, txpower, ARP filter, and beacon filter helpers.

## Control Flow
The header has little executable flow beyond `mt7925_mcu_get_cipher()`, which maps Linux WLAN cipher suite constants to firmware cipher IDs. Most contents define packed wire formats that `mcu.c` fills into skb command buffers or parses from firmware events.

## Dependencies
It includes `../mt76_connac_mcu.h` and relies on Linux/mac80211 constants such as WLAN cipher suites, nl80211 bands, packed little-endian types, and mt76 shared TLV structures.

## Integration Points
`mcu.c` is the primary consumer, but `debugfs.c`, `main.c`, `init.c`, and testmode code include this header for prototypes and firmware-facing types. The structures are the contract between host driver and MT7925 firmware.

## Risks
- All packed structure sizes and field ordering are ABI-sensitive; compiler padding is explicitly controlled and must remain so.
- Size macros must be large enough for the exact TLV combinations built in `mcu.c`; underestimation can corrupt skb construction.
- Cipher mapping returns `CONNAC3_CIPHER_NONE` for unsupported suites, so callers must reject or fall back correctly.
- Adding 320 MHz, MLO, or new EHT fields requires coordinated firmware support and updates to both layout and command builders.

## Test and Build Signals
Build signals include all users compiling against the prototypes and packed structures. Runtime validation is indirect through successful MCU commands: scans, associations, key installation, MLO setup, ROC, WoW, txpower, and testmode responses all confirm that these layouts match firmware expectations.
