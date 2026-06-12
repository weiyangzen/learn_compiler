# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_ctrl.h

## Purpose
Defines the NFP netdev control BAR ABI shared between host driver and firmware. It names fixed offsets, bitfields, mailbox layouts, ring configuration registers, statistics blocks, RSS/TLV capability locations, metadata encodings, and the parsed TLV capability structure used by the rest of the NFP net driver.

## Important APIs/Data Structures
- Control constants include `NFP_NET_CFG_CTRL`, `NFP_NET_CFG_UPDATE`, ring enable masks, MTU/freelist size, status/version/capability fields, RSS tables, TX/RX ring config offsets, interrupt control registers, stats offsets, and mailbox commands.
- Feature capability bits include checksum, VLAN, scatter/gather, LSO, RSS, VXLAN, NVGRE, BPF, live MAC updates, multicast filtering, flow steering, USO, and crypto/IPsec extensions.
- Metadata field constants describe chained/prepended RX metadata such as hash, mark, VLAN, port ID, checksum complete, connection handle, resync info, and IPsec.
- `struct nfp_net_tlv_caps` is the parsed view of firmware TLVs, including ME frequency, mailbox offset/length, representor capabilities, mailbox control-message bitmap, crypto operation offsets, vNIC stats, and TLS stream-scan sync.
- `nfp_net_tlv_caps_parse()` is declared as the parser entry point.

## Control Flow
This header has no executable control flow beyond macro composition. Runtime users read `NFP_NET_CFG_VERSION`/`CAP`/`STS`, configure ring and RSS offsets, write update bits, and then request firmware reconfiguration through the control BAR. TLV handling begins at `NFP_NET_CFG_TLV_BASE` and stops at `NFP_NET_CFG_TLV_TYPE_END`.

## Dependencies
Depends only on Linux integer/bit types directly, but the constants are consumed by `nfp_net_main.c`, `nfp_net_dp.c`, `nfp_net_sriov.c`, `nfp_net_repr.c`, `nfp_netvf_main.c`, and ethtool/debug paths in this work item.

## Integration Points
The PF and VF probe paths use version, max-ring, start-queue, and BAR-size definitions. Datapath ring setup writes TX/RX descriptor DMA addresses and MSI-X vectors through these offsets. Ettool and representor code read stats/capability fields. SR-IOV uses `NFP_NET_CFG_UPDATE_VF`, while mailbox users use the generic mailbox command/value area.

## Risks
The file is an ABI contract: changing offsets, widths, or bit meanings can silently break firmware compatibility. Several fields are versioned or mutually constrained, such as legacy VLAN/LSO variants and TLV-reserved areas. Firmware must avoid TLV overlap with fixed regions beyond `NFP_NET_CFG_TLV_BASE`.

## Test/Build Signals
Build failures would appear as missing macros or mismatched declarations in NFP net driver users. Runtime validation relies on PF/VF probe accepting firmware ABI versions, ring setup succeeding, ethtool stats/RSS operations returning coherent values, and mailbox reconfiguration commands completing without `NFP_NET_CFG_UPDATE_ERR`.
