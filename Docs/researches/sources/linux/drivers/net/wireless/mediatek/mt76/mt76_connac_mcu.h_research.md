# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76_connac_mcu.h

## Purpose
This header defines the Connac MCU firmware command ABI, TLV layouts, command encoders, and exported helper prototypes implemented by `mt76_connac_mcu.c`. It is the contract shared between chip-specific mt76 drivers and the Connac firmware command layer.

## Important APIs/data structures
Important definitions include firmware download flags (`FW_FEATURE_*`, `DL_MODE_*`, `FW_START_*`), patch section constants, MCU packet identifiers, and command encoding macros (`MCU_CMD`, `MCU_EXT_CMD`, `MCU_UNI_CMD`, `MCU_CE_CMD`, `MCU_WA_CMD`, `MCU_WM_UNI_CMD`, and related query/WA/WM variants). TX/RX descriptor structures include `struct mt76_connac2_mcu_txd`, `struct mt76_connac2_mcu_uni_txd`, and `struct mt76_connac2_mcu_rxd`.

The header defines many packed TLV payloads: BSS records (`bss_info_omac`, `bss_info_basic`, `mt76_connac_bss_basic_tlv`, QoS/HE/MBSSID records), STA records (`sta_req_hdr`, `sta_rec_basic`, `sta_rec_ht`, `sta_rec_vht`, `sta_rec_he`, `sta_rec_ra_info`, `sta_rec_sec`, and others), WTBL records (`wtbl_req_hdr`, `wtbl_generic`, `wtbl_rx`, `wtbl_ht`, `wtbl_vht`, `wtbl_ba`, `wtbl_hdr_trans`), scan records, WoW/offload records, SKU power records, and MCU event records.

## Control flow
The header has no runtime control flow, but it shapes all command construction. Inline helpers convert Linux cipher IDs to MCU cipher IDs, generate firmware download mode bits from firmware feature fields, split WCID values into low/high command fields, and append basic TLVs. The macros encode command namespace, extended command IDs, query bits, and WM/WA/CE routing into a single integer consumed by the MCU transport.

## Dependencies
The file depends on Linux bitfield helpers, endian types, mac80211/cfg80211 structures, mt76 core objects, and firmware-facing constants used by `mt76_connac_mcu.c`. It is tightly coupled to the firmware ABI: field order, packing, lengths, and bit assignments are part of the binary protocol.

## Integration points
Chip drivers include this header when they need Connac MCU operations for firmware loading, BSS/STA management, scanning, suspend, register access, and power tables. `mt76_connac_mcu.c` implements the declared APIs, while transport-specific mt76 code calls `mt76_connac2_mcu_fill_message()` through MCU ops to create command descriptors.

## Risks
The largest risk is silent ABI drift. Changing enum values, struct packing, field sizes, or command macros can break firmware communication without a compile failure. Several structures contain version-specific or chip-specific fields, so users must choose the correct command path for Connac v1, Connac2, MT7925, and MT799x. The command integer encoding combines multiple bitfields; overlapping or missing masks can route commands to the wrong MCU endpoint. Inline cipher mapping must stay aligned with mac80211 key handling.

## Test/build signals
Compiler checks should catch missing prototypes and some type mismatches, but not firmware ABI breakage. Useful signals are clean builds with `W=1`, no sparse endian warnings, successful firmware boot, successful STA/BSS setup, working scans, working WoW under `CONFIG_PM`, and no firmware command timeout logs. Any firmware response parse failure after edits to this header should be treated as a possible ABI regression.
