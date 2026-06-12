# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_prueth.h

## Purpose
`icssg_prueth.h` is the central private header for the ICSSG Ethernet driver. It defines netdev limits, firmware command constants, VLAN defaults, port and MAC enums, DMA channel state, per-port and per-device state, timestamp response layouts, inline helpers, and cross-file function declarations.

## Important APIs and Data Structures
Core data structures are `struct prueth_tx_chn`, `struct prueth_rx_chn`, `struct prueth_swdata`, `struct prueth_emac`, `struct prueth_pdata`, `struct icssg_firmwares`, `struct prueth`, `struct emac_tx_ts_response`, and `struct emac_tx_ts_response_sr1`.

Important enums and constants include `enum prueth_port`, `enum prueth_mac`, `enum prueth_swdata_type`, `enum prueth_tx_buff_type`, MTU limits, queue counts, XDP result bits, firmware status/command constants, HSR offload feature coupling, default VLAN values, and `ICSSG_NUM_*_STATS`.

Important inline helpers are `prueth_emac_slice()`, `icssg_read_time()`, `prueth_napi_to_tx_chn`, and `prueth_xdp_is_enabled()`. The header declares classifier, configuration, queue, FDB/VLAN, stats, common DMA/NAPI, timestamp, netdev, core-resource, XDP, and cleanup helpers.

## Control Flow
The header has no top-level executable control flow, but its state layout drives the driver lifecycle. `struct prueth` owns hardware resources and mode flags across both ports. `struct prueth_emac` owns a netdev port, PHY state, DMA channels, timestamp state, firmware command state, multicast/VLAN lists, stats, coalescing timers, and XDP/XSK state. `prueth_emac_slice()` maps a physical port to firmware slice and is used throughout configuration, stats, link, and DMA code.

## Dependencies
The header pulls in many kernel subsystems: BPF/XDP, Ethernet, genalloc, VLAN, HSR, interrupts, syscon, modules, net timestamping, OF/MDIO, PHY, PRUSS remoteproc, PTP, DMA/K3 UDMA glue, devlink, page pool, AF_XDP, and local ICSSG headers. Because it is included by most driver files, dependency expansion affects compile time and coupling.

## Integration Points
All listed `.c` files depend on this header for driver state and prototypes. `icssg_config.c` uses `struct prueth` and `struct prueth_emac` to write firmware memory. `icssg_ethtool.c` exposes fields from `struct prueth_emac`. `icssg_stats.c` stores counters into arrays sized here. `icssg_switchdev.c` uses mode checks and port IDs. Both main driver variants allocate and fill these structures.

## Risks
This header is a high-coupling point; field layout changes can affect DMA completion, NAPI, timestamp, XDP, switchdev, stats, and firmware command paths. Several arrays are sized by constants that must match ethtool counts and firmware ABI assumptions. `prueth_emac_slice()` returns `-EINVAL` for invalid ports, but many callers use the result as an array index after earlier validation, so invalid state can become memory corruption if unchecked.

## Test and Build Signals
Build signals are broad because nearly every ICSSG file includes this header. Runtime signals include correct netdev creation, DMA queue setup, XDP/XSK attachment, timestamping, stats accumulation, bridge/HSR state transitions, and firmware command completion. Static analysis should focus on array bounds derived from `PRUETH_NUM_MACS`, `PRUETH_MAX_TX_QUEUES`, `ICSSG_MAX_RFLOWS`, and VLAN IDs.
