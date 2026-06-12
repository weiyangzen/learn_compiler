# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/commands.c

## Purpose
This file is the QLINK command marshalling layer for the Quantenna FullMAC driver. It translates Linux cfg80211/netdev requests into firmware command skbs, sends them through the bus transport, validates QLINK replies, and converts returned TLVs into kernel data structures.

## Important APIs/Data Structures
Key exported APIs include firmware lifecycle commands (`qtnf_cmd_send_init_fw`, `qtnf_cmd_send_deinit_fw`, `qtnf_cmd_get_hw_info`), radio capability discovery (`qtnf_cmd_get_mac_info`, `qtnf_cmd_band_info_get`), interface/AP/STA operations, scan/connect/disconnect, regulatory, DFS/CAC, power, WoWLAN, bridge-domain, and OWE update commands. The common helpers are `qtnf_cmd_alloc_new_cmdskb`, `qtnf_cmd_send_with_reply`, `qtnf_cmd_send`, and TLV append/parse helpers. Major structures come from `qlink.h`: `qlink_cmd`, `qlink_resp`, per-command payloads, `qlink_tlv_hdr`, channel/band/stat records, and auth/encryption blocks.

## Control Flow
Most exported functions allocate a command skb with MAC/VIF IDs and a QLINK command ID, fill fixed fields, append aligned TLVs where needed, take `qtnf_bus_lock`, send through `qtnf_trans_send_cmd_with_resp` or the no-response wrapper, then release the lock. Reply commands validate command ID, MAC ID, VIF ID, response size, and firmware result code before parsing payloads. Capability paths parse hardware, MAC, regulatory, band, channel, interface-combination, extended-capability, and WoWLAN TLVs. Operational paths encode cfg80211 AP settings, scan requests, station flags, keys, connect parameters, channel switches, CAC, ACLs, power management, and tx power into QLINK commands.

## Dependencies
The file depends on `core.h` for `qtnf_wmac`/`qtnf_vif`, `bus.h` for bus locking and firmware state, `trans.h` through command transport calls, `cfg80211.h` and cfg80211 kernel types, `qlink.h` protocol definitions, and `qlink_util.h` conversion helpers for channels, DFS states, interface types, ACLs, regulatory rules, and bitmaps.

## Integration Points
`core.c` uses init, deinit, hardware info, MAC info, band info, interface, bridge, and PHY update commands during attach and netdev operation. cfg80211 operation implementations call most of the AP, STA, scan, connect, key, regulatory, DFS, ACL, power, WoWLAN, and OWE functions. PCIe and other bus layers provide the underlying transport via `qtnf_trans_send_cmd_with_resp`.

## Risks
The code is highly sensitive to QLINK ABI layout, endian conversion, TLV length validation, and `QTNF_MAX_CMD_BUF_SIZE` bounds. Variable-length cfg80211 inputs can overrun firmware expectations if size checks miss a TLV. Errors after partial allocation in capability parsing must leave wiphy state consistent. Firmware result codes are collapsed to Linux errno values, so unsupported or malformed firmware responses can surface as generic failures. The bus lock serializes command traffic; blocking firmware calls can stall control operations.

## Test/Build Signals
Build coverage should include this file with `CONFIG_QTNFMAC` and cfg80211 headers matching the expected API version. Useful runtime signals are successful `FW_INIT`, `GET_HW_INFO`, `MAC_INFO`, and band discovery logs, plus scan/connect/AP start command success. Exercise malformed or oversized TLVs, regulatory refresh, station stats, WoWLAN patterns, and OWE update paths because they combine variable reply parsing and dynamic allocations.
