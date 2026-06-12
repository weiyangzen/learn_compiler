# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76_connac_mcu.c

## Purpose
This file implements the shared Connac/Connac2 MCU command helper layer used by newer MediaTek mt76 wireless drivers. It builds firmware download commands, STA/BSS/WTBL TLVs, scan and scheduled-scan requests, power-limit payloads, suspend/WoW offload commands, register read/write messages, and Connac2 TX command headers. The file is a protocol encoder between mac80211/mt76 runtime state and the firmware command ABI described in `mt76_connac_mcu.h`.

## Important APIs/data structures
Key exported APIs include firmware loaders (`mt76_connac2_load_patch`, `mt76_connac2_load_ram`), low-level download controls (`mt76_connac_mcu_init_download`, `mt76_connac_mcu_start_firmware`, `mt76_connac_mcu_start_patch`, `mt76_connac_mcu_patch_sem_ctrl`), BSS/device setup (`mt76_connac_mcu_uni_add_dev`, `mt76_connac_mcu_uni_add_bss`, `mt76_connac_mcu_uni_set_chctx`), station setup (`mt76_connac_mcu_sta_cmd`, `mt76_connac_mcu_sta_ba`, `mt76_connac_mcu_add_key`), scan setup (`mt76_connac_mcu_hw_scan`, `mt76_connac_mcu_cancel_hw_scan`, `mt76_connac_mcu_sched_scan_req`, `mt76_connac_mcu_sched_scan_enable`), power setup (`mt76_connac_get_ch_power`, `mt76_connac_mcu_set_rate_txpower`), and suspend/WoW helpers under `CONFIG_PM`.

The main data flow is through `struct sk_buff` command payloads. `mt76_connac_mcu_add_tlv()` and `mt76_connac_mcu_add_nested_tlv()` append `struct tlv`-based records and update TLV counts/lengths. `struct mt76_sta_cmd_info`, `struct mt76_vif_link`, `struct mt76_wcid`, `struct mt76_phy`, and mac80211 station/vif/channel structures provide the source state. Firmware image parsing uses `struct mt76_connac2_patch_hdr`, `struct mt76_connac2_patch_sec`, `struct mt76_connac2_fw_trailer`, and `struct mt76_connac2_fw_region`.

## Control flow
Firmware patch loading first acquires a patch semaphore, validates patch section descriptors, sends each section with `PATCH_START_REQ` or `TARGET_ADDRESS_LEN_REQ`, streams bytes using `FW_SCATTER`, starts the patch, then releases the semaphore. RAM firmware loading parses trailer regions, skips `FW_FEATURE_NON_DL` regions, derives download mode flags, streams WM and optionally WA firmware, and finally issues `FW_START_REQ`.

Station setup allocates a STA request header, appends basic/capability/state TLVs, allocates nested WTBL update records, adds generic/header-transform/HT/VHT/SMPS records, then sends the completed skb. BA setup sends both WTBL BA records and STA BA records, with optional WED update before firmware send. BSS setup sends basic/QoS TLVs, optional HE and MBSSID TLVs, then channel-context RLM TLVs. Scan setup validates in-driver state, fills SSID/channel/IE/random-MAC fields, and clears scanning state only on send failure; cancel clears state and notifies mac80211 before sending cancel.

## Dependencies
This file depends on the declarations and command ABI in `mt76_connac_mcu.h`, register definitions from `mt76_connac2_mac.h` and `mt792x_regs.h`, core mt76 MCU helpers (`mt76_mcu_send_msg`, `mt76_mcu_skb_send_msg`, `mt76_mcu_msg_alloc`, `__mt76_mcu_send_firmware`), Linux firmware loading, mac80211/cfg80211 station/vif/scan/key data, and optional WED integration (`mtk_wed_device_update_msg`).

## Integration points
The exported helpers are consumed by chip-specific Connac drivers to implement mac80211 callbacks and firmware bring-up. The file is central to translating driver events such as station state changes, AMPDU setup, key installation, BSS activation, regulatory channel updates, channel context changes, scan requests, and suspend entry/exit into MCU commands. `mt76_connac2_mcu_fill_message()` integrates with the mt76 MCU transport by prepending Connac2 command TX descriptors and assigning wait sequences.

## Risks
Most risks are ABI-layout risks: packed command structs, endian conversions, TLV lengths, and feature-conditional layouts must match firmware exactly. Several flows allocate skb buffers sized from local struct estimates, so a stale size can corrupt command construction. Scan state handling relies on clearing bits on failure and firmware event completion elsewhere. Power-limit batching uses static channel lists; mismatches with regulatory tables or new bands can send incomplete SKU data. Firmware loading must release patch semaphores on all error paths, and the function does so, but any future early return could deadlock patch loading. Key handling stores CCMP material for later BIP batch updates, so ordering assumptions matter.

## Test/build signals
Build coverage should include `CONFIG_PM` enabled and disabled to cover suspend/WoW symbols. Runtime signals include successful firmware version logs, no "Download request failed", no "Failed to send patch/firmware", successful scan start/cancel completion, station association with HT/VHT/HE peers, AMPDU setup/teardown, key install for CCMP/TKIP/BIP, and suspend/resume with WoW triggers. Sparse or compiler warnings around packed structs, endian annotations, or skb size arithmetic are high-value signals.
