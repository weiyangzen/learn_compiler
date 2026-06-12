# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/fw.h

## Purpose

`fw.h` is the firmware ABI contract for the mwifiex driver. It defines the packet descriptors, host command IDs, event IDs, TLV numbers, capability bit helpers, firmware download headers, and packed command/response payload structures used by the implementation files to communicate with Marvell/NXP firmware.

This file is almost entirely declarative: there is no executable control flow, but the field order, packing, little-endian annotations, bit assignments, and flexible array layouts determine the binary wire format consumed by firmware.

## Important APIs/Data Structures

- Firmware download and dump records: `struct mwifiex_fw_header`, `struct mwifiex_fw_data`, and `struct mwifiex_fw_dump_header` describe firmware block download and firmware dump chunks.
- TX/RX descriptors: `struct txpd`, `struct rxpd`, `struct uap_txpd`, and `struct uap_rxpd` carry BSS identity, packet length/offset/type, priority, rate metadata, RSSI/SNR/NF, flags, and token fields between host and firmware.
- Generic TLV model: `struct mwifiex_ie_types_header` plus many `mwifiex_ie_types_*` structures define extensible firmware payloads for scan channels, rates, SSIDs, auth type, TSF, host MLME, WMM, HT/VHT, RSSI thresholds, multi-channel info, channel reports, and custom management IEs.
- Host command envelope: `struct host_cmd_ds_gen` and `struct host_cmd_ds_command` provide the common command header and a large union of command-specific bodies, including hardware spec, scan, association, ad-hoc, security key, power save, AP configuration, TDLS, coalesce, register, EEPROM, and station commands.
- Association/ad-hoc layouts: `struct host_cmd_ds_802_11_associate`, `struct ieee_types_assoc_rsp`, `struct host_cmd_ds_802_11_ad_hoc_start`, `struct adhoc_bss_desc`, and `struct host_cmd_ds_802_11_ad_hoc_join` are used directly by `join.c`.
- AP custom IE layouts: `struct mwifiex_ie` and `struct mwifiex_ie_list` are the storage and command payload for `ie.c`.
- Capability macros: `ISSUPP_11NENABLED`, `ISSUPP_11ACENABLED`, `ISSUPP_TDLS_ENABLED`, `IS_SUPPORT_MULTI_BANDS`, `GET_FW_DEFAULT_BANDS`, and 11n/11ac helpers gate feature-specific command construction elsewhere.
- Command/event constants: `HostCmd_CMD_*`, `EVENT_*`, `TLV_TYPE_*`, `HostCmd_ACT_*`, `MGMT_MASK_*`, and security constants are the numeric bridge between driver logic and firmware behavior.

## Control Flow

There is no runtime control flow in this header. Its effective flow is structural:

1. Bus and firmware-loading primitives define interface headers and firmware block formats.
2. Capability, band, command, action, event, and TLV constants establish numeric protocol IDs.
3. Packet descriptors define host/firmware data path metadata.
4. TLV structures define variable-length command sections.
5. Host command payload structures are collected into `struct host_cmd_ds_command`.
6. Small packed event structures define firmware event payloads parsed by event handling code outside this file.

Because the command union is shared by many command paths, the active member is selected by `command` and `size` fields, not by C type safety.

## Dependencies

- Includes `<linux/if_ether.h>` for Ethernet address and header types.
- Uses kernel integer/endian types such as `u8`, `__le16`, `__le32`, `__le64`, and `__be16`.
- Uses wireless constants and structures that are available through the including translation units and headers, including `IEEE80211_*`, `WLAN_*`, `NL80211_*`, and `ETH_ALEN`.
- Depends on constants from other mwifiex headers for values like `BAND_A`, `BAND_GN`, `MWIFIEX_MAX_VSIE_LEN`, `IEEE_MAX_IE_SIZE`, `NUM_WEP_KEYS`, and multicast list sizes.

## Integration Points

- `join.c` fills `host_cmd_ds_command.params.associate`, `adhoc_start`, and `adhoc_join`, appending TLVs defined here.
- `ie.c` uses `mwifiex_ie`, `mwifiex_ie_list`, `TLV_TYPE_MGMT_IE`, `MWIFIEX_AUTO_IDX_MASK`, `MWIFIEX_DELETE_MASK`, and management subtype masks to configure AP IEs.
- `init.c` prepares `mwifiex_opt_sleep_confirm`, calls firmware status/download hooks, and uses firmware-ready constants through bus callbacks.
- `main.c` relies on command IDs for MAC address changes, firmware version queries, BSS stop/reconfigure commands, host-sleep handling, and TX status behavior.
- Bus-specific modules use firmware download structures, interface header length, endpoint constants, and descriptor layouts.
- Event handling code outside this subset consumes `EVENT_*` IDs and event payload structures such as radar, TDLS, TX status, scan result, and firmware dump records.

## Risks

- Binary layout risk is high: packed structures, reserved fields, flexible arrays, and comments such as the warning on `struct adhoc_bss_desc` indicate firmware expects exact layouts.
- Endianness must be handled explicitly. Most firmware fields use `__le16`/`__le32`; implementations must use `cpu_to_le*` and `le*_to_cpu`.
- Variable-length TLVs and arrays require strict length accounting to avoid buffer overrun or malformed firmware commands.
- Capability bit macros are shared policy gates. A wrong bit definition or missed firmware API-version check can enable unsupported features.
- The large command union makes accidental use of the wrong member compile cleanly but produce invalid firmware payloads.
- Constants are protocol ABI, so renumbering or "cleanup" refactors can silently break hardware interaction.

## Test/Build Signals

- Compile-time structure packing and type checks are the first signal; warnings around flexible arrays, packed access, or endian conversions are meaningful.
- Build all mwifiex bus variants that include this header, because SDIO, USB, and PCIe paths may exercise different structs and constants.
- Runtime smoke signals include successful firmware download, `HostCmd_CMD_GET_HW_SPEC`, scan, association, AP start, TDLS, and power-save command completion.
- Negative signals include firmware command timeouts, malformed response sizes, association failures with impossible status values, RX/TX descriptor misparsing, or device dump parsing failures.
