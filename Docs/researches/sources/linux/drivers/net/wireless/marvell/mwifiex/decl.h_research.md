# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/decl.h

## Purpose

`decl.h` defines shared mwifiex constants, enums, and compact data structures used across the driver. It centralizes basic BSS role/type definitions, buffer sizing, management-frame layout sizes, host-MLME flags, AMPDU defaults, packet flags, TDLS status codes, WMM structures, skb control metadata, histogram limits, interface-combination counters, DFS/radar parameters, firmware dump metadata, and channel width/offset enums.

## Important APIs/Data Structures

- BSS enums: `enum mwifiex_bss_type`, `enum mwifiex_bss_role`, `GET_BSS_ROLE()`, and `BSS_ROLE_BIT_MASK`.
- Buffer and header constants: DMA alignment, RX headroom, TXPD size, minimum data header length, management header sizes, auth body sizes, RX data/cmd buffer sizes, SDIO aggregation constants, and 4K size.
- Host-MLME constants: `HOST_MLME_AUTH_PENDING`, `HOST_MLME_AUTH_DONE`, `HOST_MLME_MGMT_MASK`, `AUTH_TX_DEFAULT_WAIT_TIME`, and `WLAN_AUTH_NONE`.
- Aggregation, TDLS, retry, RTS/fragment, beacon/DTIM, and interface-count defaults.
- Packet metadata structures: `struct mwifiex_rxinfo` and `struct mwifiex_txinfo`, which are stored in skb control blocks by RX/TX paths.
- Wireless data structures: `struct mwifiex_fw_image`, `mwifiex_802_11_ssid`, `mwifiex_wait_queue`, WMM parameter/info structures, ARP Ethernet header, channel stats, histogram data, interface-combination counters, radar params, 11h interface state, firmware dump memory mappings, read/write status, and channel width/offset enums.

## Control Flow

There is no executable control flow. The header influences runtime behavior through constants and structure layouts that other modules use in queueing, command construction, cfg80211 reporting, debugfs output, packet metadata, firmware dump handling, and DFS/channel handling.

## Dependencies

The header includes Linux wait queues, timers, IEEE 802.11 definitions, ARP UAPI definitions, and cfg80211 types. It depends on kernel integer types, atomic counters, skb pointer declarations via included headers, and cfg80211 channel definitions used in `struct mwifiex_radar_params`.

## Integration Points

- `cfg80211.c` uses BSS roles/types, management-frame sizes, host-MLME flags, TDLS constants, histogram limits, interface-combination counters, radar params, and channel width/offset enums.
- `cfp.c` uses rate constants, band/channel constants, region sizing, and channel width/offset meanings.
- `cmdevt.c` uses wait queues, BSS roles/types, firmware image/state constants, and region code sizing.
- `debugfs.c` uses histogram data, BSS role macros, and packet/stat constants.
- TX/RX paths outside this subset use `mwifiex_rxinfo` and `mwifiex_txinfo` as skb side-band metadata.

## Risks

Because this header defines structure layouts shared across many modules, changing field order or sizes can break skb control block usage, firmware command assumptions, or debug/stat reporting. Constants such as max interface counts, histogram dimensions, and header lengths must remain consistent with firmware and other driver code. Packed structures map external frame/TLV formats; alignment or endian changes require care. Some constants encode policy, such as TDLS thresholds and AMPDU windows, so changes can alter runtime performance or interoperability.

## Test/Build Signals

Build signals include broad recompilation of mwifiex modules without type or macro conflicts. Runtime signals include correct skb metadata propagation, valid management/auth frame sizes, stable histogram bounds, correct BSS role decisions, firmware dump state handling, and cfg80211 DFS/channel behavior using the channel width and offset enums.
