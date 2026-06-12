# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_main.h

## Purpose
- This header defines the original X-Gene Ethernet driver's central private state, ring model, ops table interfaces, frame/ring constants, and helper declarations.
- It is the main contract shared by all original X-Gene driver translation units.

## Important APIs/Data Structures
- `struct xgene_enet_desc_ring` stores ring identity, indexes, IRQ mailbox state, descriptor memory, buffer/page pools, NAPI, SKB/page arrays, and per-ring counters.
- Ops tables `xgene_mac_ops`, `xgene_port_ops`, `xgene_ring_ops`, and `xgene_cle_ops` abstract MAC, port, ring-manager, and classifier implementations.
- `struct xgene_enet_pdata` is the per-device state tying netdev, MDIO, clocks, platform device, rings, queues, MMIO bases, classifier, stats, ops, link work, port/ring numbering, MSS state, GPIO/SFP, and pause settings together.

## Control Flow
- The header does not execute code, but all original driver modules use `xgene_enet_pdata` and ops tables to coordinate probe-time setup and runtime datapath behavior.
- `xgene_enet_dst_ring_num()` derives hardware destination ring numbers from resource-manager state and ring number.

## Dependencies
- Includes Linux ACPI, clock, EFI, IRQ, IO, OF, MDIO X-Gene, module, IP networking, prefetch, VLAN, and PHY headers.
- Includes local hardware, classifier, and ring2 headers.

## Integration Points
- Centralizes the data model consumed by main, hardware, SGMAC, XGMAC, ring2, classifier, and ethtool modules.
- The ops tables declared here are populated by implementation files and selected by `xgene_enet_main.c` according to hardware mode.

## Risks
- The listed file contains duplicate `spinlock_t mac_lock;` fields, which is a direct compile-risk in standard C because duplicate struct member names are invalid.
- Any layout change can affect offset-based ethtool stats, ring handling, and all ops implementations.
- This header has broad include dependencies, so small API drift in Linux networking/PHY/MDIO headers affects every original X-Gene object.

## Test/Build Signals
- Build signal is all original driver objects compiling against the shared private structure definitions.
- Runtime signal is correct sharing of rings, ops, link state, stats, and resource IDs across modules.
