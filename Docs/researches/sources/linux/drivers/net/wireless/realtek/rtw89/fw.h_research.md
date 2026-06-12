# Research: sources/linux/drivers/net/wireless/realtek/rtw89/fw.h

## Purpose

`fw.h` is the central firmware ABI header for the Realtek `rtw89` wireless driver. It defines the on-wire/on-firmware layouts, bit fields, command identifiers, helper packers, and public firmware-facing function prototypes used to load firmware, parse firmware images, send H2C commands, receive C2H reports, and dispatch chip-specific firmware operations.

The file is mostly declarative: it does not implement firmware algorithms, but it fixes the binary contracts that implementations must obey. Its scope spans firmware download, firmware feature elements, MAC control tables, rate adaptation, scan offload, packet offload, beacon updates, power save, WoWLAN/AOAC, Bluetooth coexistence, MCC/MRC/MLO scheduling, RF calibration offload, and transmit-power/regulatory data.

## Important APIs and Data Structures

Firmware download and image parsing are described by `enum rtw89_fw_dl_status`, `struct rtw89_fw_hdr`, `struct rtw89_fw_hdr_v1`, `struct rtw89_fw_hdr_section(_v1)`, `struct rtw89_fw_dynhdr_hdr`, `struct rtw89_fw_dynhdr_sec`, `struct rtw89_fw_hdr_section_info`, and `struct rtw89_fw_bin_info`. These structures encode section count, version, commit id, header size, dynamic header presence, DSP checksum, secure sections, MSSC metadata, and per-section download addresses and lengths. `FWDL_SECTION_MAX_NUM`, `FWDL_SECTION_PER_PKT_LEN`, security-section constants, and `FWDL_WAIT_CNT`/USB variants bound firmware transfer and readiness waits.

H2C/C2H register-mailbox support is represented by `struct rtw89_mac_h2c_info`, `struct rtw89_mac_c2h_info`, `struct rtw89_h2creg_hdr`, `struct rtw89_c2hreg_hdr`, `struct rtw89_c2hreg_phycap`, and the `rtw89_mac_h2c_type`/`rtw89_mac_c2h_type` enums. These give the small register path for feature discovery, scheduler TX enable, PHY capability reports, WOW CPU I/O acknowledgements, AOAC reports, and power-save leave acknowledgements.

Packet H2C/C2H command framing uses `struct fwcmd_hdr`, `struct rtw89_c2h_hdr`, `struct rtw89_fw_c2h_attr`, `RTW89_SKB_C2H_CB()`, `H2C_HEADER_LEN`, `H2C_HDR_*`, and `RTW89_C2H_HDR_*`. Command classification constants split firmware commands into categories and classes such as MAC, OUTSRC, WOW, PS, firmware download, frame exchange, address CAM, firmware offload, security CAM, BA CAM, MCC, MLO, MRC, AP, RA, DM, RF register, and RFK.

Command payload layouts cover many firmware services:

- Security and EDCA: `RTW89_SET_FWCMD_SEC_*`, `RTW89_SET_EDCA_*`, and EDCA parameter masks.
- CMAC/DMAC/CCTL tables: the large `SET_CMC_TBL_*` inline packers and `struct rtw89_h2c_cctlinfo_ud_g7` / `struct rtw89_h2c_cctlinfo_ud_be` with paired word and mask fields.
- Rate adaptation: `struct rtw89_h2c_ra`, `struct rtw89_h2c_ra_v1`, RA bit masks, and `struct rtw89_c2h_ra_rpt`.
- Beacon and association state: `struct rtw89_h2c_bcn_upd`, `struct rtw89_h2c_bcn_upd_be`, `struct rtw89_h2c_tbtt_tuning`, `struct rtw89_h2c_role_maintain`, `struct rtw89_h2c_join`, `struct rtw89_h2c_join_v1`, and `enum rtw89_fw_sta_type`.
- Block-ack CAM: `struct rtw89_h2c_ba_cam`, `struct rtw89_h2c_ba_cam_v1`, and BA CAM init structures.
- Scan offload: `struct rtw89_mac_chinfo_ax`, `struct rtw89_mac_chinfo_be`, `struct rtw89_h2c_chinfo(_be)`, `struct rtw89_h2c_scanofld`, `struct rtw89_h2c_scanofld_be`, `struct rtw89_c2h_scanofld`, scan timing constants, scan reason/status enums, and AX/BE list-size limits.
- WoWLAN/AOAC/offloads: `struct rtw89_h2c_wow_global`, `struct rtw89_h2c_cfg_nlo`, `struct rtw89_h2c_wow_wakeup_ctrl`, `struct rtw89_h2c_wow_cam_update`, `struct rtw89_h2c_wow_payload_cam_update`, `struct rtw89_h2c_wow_gtk_ofld`, `struct rtw89_h2c_arp_offload`, `struct rtw89_c2h_wow_aoac_report`, beacon-filter and RSSI/throughput offload structures.
- Bluetooth coexistence: BTC H2C class/set enums, CX driver info enums, `struct rtw89_h2c_cxhdr(_v7)`, CX role/init/control payloads, and many `RTW89_SET_FWCMD_CX*` byte/word packers.
- MCC/MRC/MLO: H2C function enums and wait-condition macros, MCC add/start/stop/TSF/duration request structures, MRC add/start/delete/TSF/sync/duration structures, MLO link config request/report structures, and C2H status/TSF report structures.
- RF offload and RFK: RF H2C page sizing, RF register info, RF notification/pre-info structures, RF calibration H2C payloads for TSSI/IQK/DPK/TXGAPK/DACK/RXDCK/TAS/TXIQK/CIM3K, and RF C2H report/log structures.
- Firmware elements: `struct rtw89_mfw_hdr`, `struct rtw89_mfw_info`, `enum rtw89_fw_element_id`, `struct rtw89_fw_element_hdr`, transmit-power/regulatory element entries, AFE sequence enums, tx-power tracking config, and default required-element bitmaps for AX/BE firmware.

The exported prototypes at the end of the header form the driver-facing API. They include firmware recognition/download/completion, log preparation/dump, raw H2C allocation and send helpers, CMAC/DMAC/CAM/beacon/join/offload/scan/WoW/MCC/MRC/MLO/RF helpers, C2H work handlers, and chip-dispatch wrappers such as `rtw89_chip_h2c_default_cmac_tbl()`, `rtw89_chip_h2c_ba_cam()`, and `rtw89_chip_h2c_wow_cam_update()`.

## Control Flow

The intended firmware lifecycle begins with firmware recognition (`rtw89_fw_recognize()`, `rtw89_fw_recognize_elements()`, and `rtw89_early_fw_feature_recognize()`), then readiness checks (`rtw89_fw_check_rdy()`), firmware download (`rtw89_fw_download()`), and asynchronous load completion via `rtw89_load_firmware_work()` / `rtw89_wait_firmware_completion()`. Header structures and version helpers determine whether the image is a multi-firmware container (`RTW89_MFW_SIG`) or a direct firmware header.

Normal command flow is host-to-controller. Callers allocate or populate an H2C buffer, use inline setters to place little-endian fields into exact firmware-defined bit positions, wrap it with `rtw89_h2c_pkt_set_hdr()` or raw H2C helpers, then send it through the implementation behind the prototypes. Some H2C commands request completion using `rack`/`dack` bits and wait-condition macros for WOW, PS, firmware offload, scan offload, MCC, MLO, and MRC.

C2H control flow is interrupt-safe intake followed by deferred processing. `rtw89_fw_c2h_irqsafe()` accepts firmware events in IRQ context, `rtw89_fw_c2h_work()` processes queued events, `RTW89_SKB_C2H_CB()` stores decoded category/class/function/length metadata in `skb->cb`, and report-specific structures/macros decode payloads for RA, scan, beacon update completion, packet offload responses, MCC/MRC status, MLO link config, WoW AOAC, power interrupts, and RFK logs.

Several inline chip wrappers dispatch through `rtwdev->chip->ops`. This keeps callers stable while allowing chip families to choose AX, G7, BE, or optional operations. Multi-link wrappers iterate over station links with `rtw89_sta_for_each_link()` for operations such as AMPDU CMAC and BA CAM updates.

## Dependencies

This header directly includes `core.h`, so many referenced driver types are declared outside this file: `struct rtw89_dev`, `rtw89_chip_info`, `rtw89_chip_variant`, `rtw89_fw_info`, `rtw89_vif`, `rtw89_vif_link`, `rtw89_sta`, `rtw89_sta_link`, `rtw89_ra_info`, `rtw89_scan_option`, `rtw89_wow_*`, `rtw89_btc_*`, `rtw89_chan`, `rtw89_phy_idx`, and chip operation tables.

It depends heavily on Linux kernel primitives and helpers: fixed-width integer aliases, `__le16`/`__le32`/`__le64`, `__packed`, flexible arrays, `__counted_by`, `BIT`, `GENMASK`, `FIELD_PREP`, `le32p_replace_bits()`, `le16p_replace_bits()`, `u8p_replace_bits()`, `le32_get_bits()`, `static_assert`, `struct sk_buff`, `struct firmware`, `struct work_struct`, `struct wiphy`, `struct wiphy_work`, `struct list_head`, and cfg80211/mac80211 structures such as `ieee80211_scan_request`, `ieee80211_ampdu_params`, and P2P NoA descriptors.

The ABI also depends on firmware-side contracts that are not expressed as C type checking: exact word ordering, command category/class/function numbers, packed layout, little-endian encoding, command length limits, completion tags, and version-specific layout differences between AX, G7, BE, V0/V1/V2/V3, and legacy/current firmware formats.

## Integration Points

The primary integration point is the rest of the `rtw89` driver, especially implementation files that include this header to construct H2C payloads, parse C2H events, and select chip-specific operations. `fw.h` bridges driver state (`rtwdev`, VIF links, STA links, channel context, scan options, WOW state, BTC state, RF state) to firmware binary protocols.

The firmware loader integrates with the kernel firmware API through `struct firmware`, multi-firmware headers, firmware element IDs, RFE data loading (`rtw89_load_rfe_data_from_fw()`), and chip/variant-specific filename construction via `rtw89_fw_get_filename()`.

Networking integration happens through mac80211/cfg80211 workflows: association/join role maintenance, beacon updates, hardware scan and PNO scan offload, BA/AMPDU setup, rate adaptation reports, EDCA, packet offload, WoWLAN wake reasons, GTK/ARP/keep-alive/disconnect offloads, P2P power save actions, MLO link configuration, and multi-role/multi-channel scheduling.

Hardware/PHY integration is exposed through RF register H2C paging, RFK offload commands and C2H logs, power tracking and regulatory firmware elements, AFE power sequences, TX power by-rate/limit/shape tables, and PHY capability C2H register reports.

## Risks

The main risk is ABI drift. Most structures are packed binary contracts with many literal bit positions; changing field order, inserting fields into compatibility-sensitive transmit-power/regulatory entries, or using the wrong versioned layout can silently corrupt firmware commands.

Length and bounds handling is critical. H2C buffers are capped by `RTW89_H2C_MAX_SIZE`, firmware sections by `FWDL_SECTION_MAX_NUM`, scan lists by derived AX/BE limits, packet offload IDs by firmware responses, and RF pages by `RTW89_H2C_RF_PAGE_SIZE`/`RTW89_H2C_RF_PAGE_NUM`. Flexible arrays and nested flexible layouts require callers to allocate exact sizes.

Endianness and alignment are non-negotiable. The file consistently uses little-endian fields and bit-replacement helpers; direct host-order writes into packed command buffers would break on non-little-endian or strict-alignment environments.

Version skew is explicit throughout the header. There are duplicate or variant command structures for v1/v2/v3, G7, BE, AX scan, BE scan, legacy multi-firmware headers, V0/V1 WoW CAM, and EHT-capable RA. Callers must select the matching structure based on chip and firmware feature detection.

Asynchronous completion paths can fail by timeout or stale events. The header defines USB-specific shorter timeouts, completion buffer size assertions for MCC/MRC TSF reports, C2H scan event metadata, and purge support for obsolete scan events; misuse can produce hangs, dropped events, or misattributed completions.

Security-sensitive surfaces include secure firmware sections, firmware download security status, WoW GTK/AOAC material, ARP/keep-alive payloads, security CAM updates, and key/IV report parsing. Incorrect packing can expose keys, fail rekey handling, or leave firmware wake logic inconsistent.

## Test and Build Signals

Useful build signals are compile-time rather than unit-test oriented. This header should be exercised by building the `rtw89` driver with configurations that cover AX, BE, WoWLAN, scan offload, MCC/MRC/MLO, RFK, and USB/PCI variants. The compiler will validate type visibility from `core.h`, packed flexible-array syntax, duplicate prototype compatibility, inline helper syntax, and chip operation wrapper signatures.

`static_assert()` checks in this file protect `skb->cb` storage for `struct rtw89_fw_c2h_attr` and completion-buffer sizing for MCC/MRC TSF report structures. These are important early indicators that C2H metadata and synchronous report storage still fit their shared buffers.

Runtime validation should focus on firmware load and readiness, H2C done-ack paths, scan start/stop completion, packet offload add/delete/read responses, WOW suspend/resume wake reports, RA report parsing, beacon update acknowledgements, MCC/MRC TSF/status reports, MLO link config reports, RFK report logs, and firmware element recognition for tx power/regulatory data.

No tests were run for this report; the work was limited to source inspection of `sources/linux/drivers/net/wireless/realtek/rtw89/fw.h`.
