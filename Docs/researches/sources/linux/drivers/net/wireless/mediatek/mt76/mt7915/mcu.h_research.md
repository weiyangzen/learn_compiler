# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/mcu.h

## Purpose

This header defines the MT7915-specific MCU command ABI used by `mcu.c` and the rest of the driver. It contains packed request/notification structures, firmware event payload layouts, TLV substructures, command action enums, rate/power/spatial-reuse constants, and size limits for BSS and beacon offload messages.

## Important APIs/Data Structures

- Thermal, CSA, BCC, RDD, and background-chain notification/control structures define firmware-to-host and host-to-firmware payloads: `mt7915_mcu_thermal_ctrl`, `mt7915_mcu_thermal_notify`, `mt7915_mcu_csa_notify`, `mt7915_mcu_bcc_notify`, `mt7915_mcu_rdd_report`, and `mt7915_mcu_background_chain_ctrl`.
- EEPROM, PHY rate, MIB, txpower, EDCA, and MURU payloads are represented by `mt7915_mcu_eeprom`, `mt7915_mcu_eeprom_info`, `mt7915_mcu_phy_rx_info`, `mt7915_mcu_mib`, `mt7915_mcu_txpower_sku`, `struct edca`, `mt7915_mcu_tx`, and `mt7915_mcu_muru_stats`.
- BSS TLV layouts include BMC rate, RA, HW AMSDU, BSS color, HE basics, beacon offload, beacon countdown, MBSSID, beacon content, in-band discovery, and protection structures.
- Enums describe firmware actions and subcommands for ATE/testmode, firmware logs, TWT agreements, WA parameter commands, MMPS, rate parameters, txpower feature control, OBSS spatial reuse, thermal protection, TX beamforming, MURU platform/debug, and SER recovery.
- Size constants `MT7915_MAX_BEACON_SIZE`, `MT7915_BEACON_UPDATE_SIZE`, `MT7915_MAX_BSS_OFFLOAD_SIZE`, and `MT7915_BSS_UPDATE_MAX_SIZE` bound skb allocation and offload payload construction.

## Control Flow

- The header itself has no executable control flow, but it determines how `mcu.c` builds and parses firmware messages.
- Notification structures are consumed after `mt7915_mcu_rx_event()` classifies an skb as unsolicited. The RX header `struct mt76_connac2_mcu_rxd_hdr` prefixes several notify payloads so handlers can cast directly into typed layouts.
- BSS update flow uses the BSS TLV structures and size constants to allocate a STA request skb, append TLVs, and nest beacon sub-TLVs while updating `sub_ntlv` and length fields.
- STA/rate-control flow uses rate parameter enums such as `RATE_PARAM_FIXED`, `RATE_PARAM_MMPS_UPDATE`, and `RATE_PARAM_SPE_UPDATE` when constructing RA fixed-control commands.
- Txpower flow uses `TX_POWER_LIMIT_*` and `TX_POWER_INFO_*` enums to select enable, table, frame, frame-min, or query formats for `MCU_EXT_CMD(TX_POWER_FEATURE_CTRL)`.
- Thermal, SPR, TXBF, MURU, and SER enums map high-level driver operations into numeric firmware actions.

## Dependencies

- The header includes `../mt76_connac_mcu.h`, which supplies shared connac MCU headers, TLV base structures, BSS/STA tag definitions, and command helpers referenced by these MT7915-specific structures.
- It relies on constants from `mt7915.h` when compiled through driver files, including SKU table sizes and beacon/TXD sizing relationships.
- The structure fields mirror firmware ABI expectations, so they depend on packed layout, little-endian integer types, and stable enum values.
- mac80211/cfg80211 semantic dependencies are visible in names and comments: HE BSS color, OBSS PD/SPR, EDCA queues, TWT agreements, DFS RDD reports, and rate-control fields.

## Integration Points

- `mcu.c` is the direct implementation consumer and casts skb data into these structures for both TX command construction and RX event parsing.
- `main.c` triggers commands whose payload formats are defined here, especially BSS updates, rate-control changes, thermal controls, spatial reuse, TWT, and txpower.
- Firmware images loaded by `mcu.c` must understand the exact tags, enum values, and payload lengths defined here.
- mt76 connac generic TLV builders allocate base request envelopes, while this header supplies MT7915-specific payload bodies appended into those envelopes.

## Risks

- Packed structures are ABI-critical. Adding padding, changing field order, or using host-endian values where `__le16`/`__le32` is expected can break firmware communication.
- Size constants must cover every TLV combination built in `mcu.c`. Underestimation can lead to skb overflow or rejected beacon/BSS offload commands.
- Numeric enum values are not self-validating. Reusing or renumbering values such as SER actions, TX power formats, SPR actions, or rate parameters can invoke the wrong firmware operation.
- Some structures contain variant-specific assumptions, such as txpower table lengths and MIB offsets. Chip differences must be handled in code that uses these layouts.
- Notification structs assume skb data contains enough bytes for direct casts; malformed firmware events or mismatched firmware versions can expose parsing risks.

## Test/Build Signals

- Build signal: all packed structures and constants must compile with `mcu.c`; missing definitions surface as compile errors in the many TLV builders.
- Firmware ABI signal: successful BSS/STA setup, beacon offload, radar reports, thermal notifications, and txpower programming indicate that structure layouts match the loaded firmware.
- Boundary signal: AP beacon templates near `MT7915_MAX_BEACON_SIZE` and full BSS update TLV combinations exercise the size constants.
- Variant signal: MT7915 versus MT7916/MT798x firmware operation should validate chip-specific paths that reuse the same header structures.
