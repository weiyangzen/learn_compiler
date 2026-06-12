# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_ppe.h

## Purpose

`mtk_ppe.h` defines the software and hardware data contract for MediaTek PPE flow offload. It describes FOE entry bitfields and packet types, CPU punt reasons, all supported FOE entry layouts, software flow tracking objects, PPE state, accounting records, and the PPE API exported to Ethernet, WED, debugfs, and tc offload code.

## Important APIs/Data Structures

- FOE constants define entry count, hash mask, timeout, `ib1`/`ib2` masks, NETSYS v1/v2/v3 layout differences, WDMA metadata fields, and packet types such as IPv4 HNAPT, IPv4 route, bridge, DS-LITE, IPv6 route, and 6RD.
- `struct mtk_foe_mac_info` stores VLAN/etype, source/destination MAC halves, PPPoE ID, and WDMA/Wi-Fi metadata.
- `struct mtk_foe_bridge`, `struct mtk_foe_ipv4`, `struct mtk_foe_ipv4_dslite`, `struct mtk_foe_ipv6`, and `struct mtk_foe_ipv6_6rd` model hardware FOE formats.
- `struct mtk_foe_entry` places `ib1` before a union of all entry payload formats.
- `struct mtk_flow_entry` tracks one software offload cookie, hash, PPE index, WED index, L4/L2/subflow type, hlist/rhashtable nodes, and stored FOE data.
- `struct mtk_ppe` contains hardware base, FOE/MIB DMA memory, software flow buckets, L2 rhashtable, and accounting state.
- Inline `mtk_ppe_check_skb()` throttles expensive hardware checks to at most once per hash per tenth of a second.

## Control Flow

The header supplies declarations; actual control flow is implemented in `mtk_ppe.c` and `mtk_ppe_offload.c`. Offload setup creates a `struct mtk_flow_entry`, prepares a `struct mtk_foe_entry`, commits it to the PPE object, and later clears or queries it by cookie. RX/WED paths use `mtk_ppe_check_skb()` to invoke `__mtk_ppe_check_skb()` when a hardware hash needs software binding.

## Dependencies

It depends on kernel bitfield and rhashtable APIs. It is included by `mtk_eth_soc.h`, so its definitions become part of the broad MediaTek Ethernet private API. It uses networking types such as `struct sk_buff`, `ETH_ALEN`, IP protocol fields, and DMA address types via included headers from consumers.

## Integration Points

- `mtk_ppe.c` implements the declared APIs and manipulates all FOE and PPE structures.
- `mtk_ppe_offload.c` allocates `struct mtk_flow_entry` and uses setter/commit/clear/stat APIs.
- `mtk_ppe_debugfs.c` decodes `struct mtk_foe_entry` contents for debugfs.
- `mtk_wed.c` calls `mtk_ppe_check_skb()` to tie WED packets back into PPE binding.
- `mtk_eth_soc.h` uses `struct mtk_ppe *ppe[3]` and FOE helper declarations for the main Ethernet state.

## Risks

- The packed hardware formats are layout-sensitive; changing fields can break DMA-visible table entries.
- `struct mtk_flow_entry` uses unions for list/rhashtable membership and FOE/subflow data, so code must respect the `type` discriminator.
- Bit definitions for NETSYS generations overlap; consumers must branch on SoC version before using masks.
- `MTK_PPE_ENTRIES` and `MTK_PPE_ENTRIES_SHIFT` must remain synchronized with PPE table configuration in `mtk_ppe_start()`.

## Test/Build Signals

- Built whenever `mtk_ppe.c`, `mtk_ppe_offload.c`, or `mtk_ppe_debugfs.c` are built as part of `CONFIG_NET_MEDIATEK_SOC`.
- Compile failures here are usually broad because `mtk_eth_soc.h` includes it.
- Runtime signals include correct tc offload installation, FOE debugfs decoding, WED PPE checks, and sane flow stats/idletime values across NETSYS generations.
