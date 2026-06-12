# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_prueth.h

## Purpose
`icssm_prueth.h` is the central private header for the ICSSM PRU Ethernet driver. It defines protocol modes, queue and port IDs, firmware metadata, PRUSS memory identifiers, per-port and per-device state, and the helper functions shared between the EMAC core, switch support, and switchdev support.

## Important APIs/Data Structures
- `enum pruss_ethtype` defines supported firmware behaviors: EMAC, HSR, PRP, SWITCH, and MAX; helper macros identify EMAC and SWITCH mode.
- `struct prueth_queue_desc`, `struct prueth_queue_info`, and `struct prueth_packet_info` describe firmware rings, memory ranges, and decoded buffer-descriptor metadata.
- `enum prueth_port`, `enum prueth_mac`, `enum prueth_port_queue_id`, and `enum prueth_queue_id` normalize host/MII port identities and per-port queue IDs.
- `struct prueth_firmware` and `struct prueth_private_data` provide per-PRU firmware filenames and SoC capabilities.
- `struct prueth_emac` stores one netdev/PHY/NAPI/remoteproc instance plus queue pointers, port identity, locks, multicast filter mask, hrtimer, stats, and offload mark.
- `struct prueth` stores shared PRUSS resources, memory regions, ICSS IEP, firmware data, DT nodes, registered netdevs, bridge/FDB state, notifiers, current Ethernet type, OCMC size, configured port bitmap, and bridge membership bitmap.
- Declares shared functions for packet parsing/RX and multicast filtering.

## Control Flow
This header does not implement control flow, but it determines the control topology. `icssm_prueth.c` allocates and initializes `struct prueth` during platform probe, then fills `struct prueth_emac` for each DT port. Open/stop paths update `emac_configured`, `eth_type`, queue descriptor pointers, and firmware-backed memory using the constants and enums from this header. Switch/FDB and switchdev paths dereference `fdb_tbl`, bridge fields, and notifier blocks declared here.

## Dependencies
Includes Linux PHY/types, PRUSS driver and remoteproc PRUSS APIs, plus local `icssm_switch.h`, `icssm_prueth_ptp.h`, and `icssm_prueth_fdb_tbl.h`. The definitions assume Linux Ethernet constants such as `ETH_HLEN`, `VLAN_HLEN`, `ETH_DATA_LEN`, and `ETH_ALEN`.

## Integration Points
All ICSSM implementation files in this group include this header directly or indirectly. It is also the contract between netdev private data and switchdev/FDB code: switchdev events cast netdev private data to `struct prueth_emac`, and switch code uses `struct prueth` to access shared RAM, bridge state, and FDB memory. Firmware integration is represented by the queue descriptor and packet-info bit semantics.

## Risks
Because this header encodes shared state, layout or enum changes can break assumptions in multiple `.c` files and firmware-facing memory offsets. `emac_configured` and `br_members` are bitmaps keyed by `enum prueth_port`, which starts at host port 0 and physical ports 1/2; incorrect bit use can affect mode switching. Queue pointer fields are `__iomem` and must only be used with I/O accessors. Future protocol modes HSR/PRP are enumerated but not fully implemented in the listed code paths.

## Test/Build Signals
Compile failures here would surface broadly across ICSSM files. Build should verify PRUSS and remoteproc header availability and that struct declarations are visible without circular include failure. Runtime validation comes indirectly from successful EMAC and switch open/stop, queue operation, bridge offload, and multicast filtering because these exercise the shared structs.
