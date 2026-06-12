# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/mcu.h

## Purpose

`mcu.h` defines the binary protocol structures, TLV tags, command parameters, event payloads, and size constants used by `mcu.c` to communicate with MT7996-family firmware. It is a firmware ABI header, not a general driver-state header.

The file groups protocol definitions for MCU RX descriptors, UNI events, thermal/RDD/EEPROM/MIB reports, BSS updates, station records, MLD operations, header translation, beamforming, rate control, channel/radar/efuse/RRO/spatial-reuse commands, and fixed-rate tables.

## Important APIs/Data Structures

- `struct mt7996_mcu_rxd` describes MCU event/response headers, including event IDs, sequence, UNI option bits, extended event ID, and source-to-destination index.
- `struct mt7996_mcu_uni_event` is the common UNI command result with command ID and status.
- Event payloads include `mt7996_mcu_rdd_report`, `mt7996_mcu_all_sta_info_event`, `mt7996_mcu_wed_rro_event`, RRO BA event variants, and `mt7996_mcu_thermal_notify`.
- EEPROM protocol types include `mt7996_mcu_eeprom_update`, `mt7996_mcu_eeprom_access`, `mt7996_mcu_eeprom_access_event`, and `union eeprom_data`.
- BSS TLVs include rate, RA, RLM/RF channel, color, beacon content/countdown/MBSSID, security, timing, power save, MLD, protection, and MLD link operation structures.
- Station TLVs include HT, BA, EHT, security key, RA, fixed RA, header translation, MLD setup, and EHT MLD structures.
- Size macros such as `MT7996_BSS_UPDATE_MAX_SIZE`, `MT7996_STA_UPDATE_MAX_SIZE`, `MT7996_BEACON_UPDATE_SIZE`, and `MT7996_MAX_BEACON_SIZE` bound skb allocation for firmware messages.
- Enums define firmware tag/action values such as `UNI_RRO_*`, `UNI_CMD_SR_*`, `UNI_CMD_SER_*`, `UNI_EFUSE_*`, `UNI_BAND_CONFIG_*`, `RATE_PARAM_*`, and beamforming actions.

## Control Flow

This header has no executable control flow. Its definitions shape control flow in `mcu.c`: callers allocate a message, append one or more TLVs with tags from this file, and send the buffer to a specific UNI or legacy MCU command. Responses and unsolicited events are cast back to these packed layouts after the MCU RX descriptor.

The size macros are part of that flow because they determine the maximum allocation before variable sets of TLVs are appended. Event dispatch also depends on tag enums defined here, for example WED RRO BA session status/delete tags and all-station information tags.

## Dependencies

- Includes `../mt76_connac_mcu.h` for shared Connac MCU descriptors, generic TLV definitions, station/BSS record constants, and PHY/rate types used by this protocol.
- Depends on Linux/mac80211 integer, endian, packed-structure, and flexible-array conventions available through the including C files and shared mt76 headers.
- Several structures embed constants from mac80211 such as `IEEE80211_NUM_ACS` and MT76 band counts.

## Integration Points

- `mcu.c` is the primary consumer and casts skb payloads to these structures for both requests and responses.
- `mt7996.h` declares public MCU functions whose command payloads are mostly defined here.
- Firmware blobs must interpret these exact layouts and tag values, making this header a contract between the Linux driver and MediaTek firmware.
- RRO/WED, DFS, thermal, EEPROM, rate-control, MLO, and beacon offload features in other driver files depend indirectly on these definitions through exported MCU functions.

## Risks

- Packed binary layouts are fragile. Field reordering, padding changes, endian mistakes, or length miscalculation can break firmware communication.
- Size macros can become stale if TLV structures grow or new mandatory TLVs are added, causing skb overrun risk or truncated firmware updates.
- Several enum blocks use plain numeric values without explicit namespacing in C, so collisions or wrong tag/action reuse can be hard to diagnose.
- Flexible arrays and unions for EEPROM/all-station data require response-length validation in consumers; this header alone does not enforce bounds.
- MLD and EHT structures encode new multi-link behavior, where wrong link IDs or WCID mappings can affect multiple links rather than one peer.

## Test/Build Signals

- Build checks should catch missing shared Connac definitions, changed mac80211 constants, and incompatible struct field names used by `mcu.c`.
- ABI-sensitive compile signals include `__packed` layout warnings, flexible-array misuse, and allocation-size expressions involving these structures.
- Runtime validation should cover MCU command ACKs for BSS/STA updates, beacon offload, rate control, EEPROM/efuse access, thermal events, RDD reports, and RRO BA events.
- Firmware compatibility tests should include all supported chip variants because some tags and cipher modes are interpreted differently by MT7996, MT7992, and MT7990 firmware.
