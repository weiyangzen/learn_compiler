# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/fs_enet-main.c

## Purpose
Implements the common net_device driver for legacy Freescale `fs_enet` Ethernet, including probe/remove, NAPI Rx/Tx processing, descriptor ring management, transmit path, IRQ handling, phylink integration, ethtool support, and timeout recovery.

## Important APIs/data structures
Main data structures are `struct fs_enet_private`, `struct fs_platform_info`, buffer descriptor rings, SKB arrays, and `struct fs_ops` backend callbacks. Important ops tables are `fs_enet_netdev_ops`, `fs_ethtool_ops`, and `fs_enet_phylink_mac_ops`.

## Control flow
Probe selects backend ops from OF match data, allocates platform/private/netdev state, creates phylink, calls backend `setup_data()` and `allocate_bd()`, initializes ring pointers and NAPI, and registers the netdev. Open initializes descriptors, enables NAPI, requests the IRQ, connects phylink, starts phylink and queue. Interrupts read backend events, clear non-NAPI events, report errors, disable NAPI interrupts, and schedule polling. NAPI reclaims Tx descriptors, receives Rx frames, refreshes descriptors, and reenables events when work completes. Link-up/down calls backend restart/stop.

## Dependencies
Depends on Linux netdev, NAPI, DMA mapping, phylink/PHY, ethtool, OF helpers, and backend `fs_ops` implementations in `mac-fec.c`, `mac-fcc.c`, and `mac-scc.c`.

## Integration points
The file is backend-neutral; hardware-specific register work is delegated through `fs_ops`. MDIO providers expose PHY buses used by phylink. OF match data selects backend ops for SCC/FCC/FEC compatibles.

## Risks
Descriptor ownership, DMA mapping, and SKB replacement are delicate. Timeout recovery restarts phylink under RTNL and must avoid close-time deadlocks. Probe cleanup has multiple staged exits. `tx_free` thresholds depend on `MAX_SKB_FRAGS` and ring sizes.

## Test/build signals
Build signal is successful linking with selected backend ops. Runtime signals include netdev registration, successful open with IRQ and phylink connection, NAPI packet flow, no DMA mapping leaks, and clean remove.
