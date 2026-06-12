# Research: sources/linux/drivers/net/ethernet/ibm/emac/core.c

## Purpose

`core.c` is the main PowerPC 4xx EMAC network driver. It binds device-tree EMAC platform devices, coordinates MAL DMA channels plus optional ZMII/RGMII/TAH helpers, registers the Linux `net_device`, handles PHY setup, and implements packet TX/RX, link management, ethtool, MII ioctls, and reset recovery.

## Important APIs/Data Structures

- `struct emac_instance` from `core.h` is the per-port private state: mapped EMAC registers, MAL channel ownership, optional bridge devices, PHY state, rings, SKB arrays, stats, work items, and locks.
- `emac_netdev_ops` and `emac_gige_netdev_ops` provide the netdev entry points; the gigabit version adds SG TX and MTU changes.
- `emac_commac_ops` and `emac_commac_sg_ops` are the callbacks registered with MAL for TX completion, RX polling, RX peeking, and descriptor-error handling.
- `emac_ethtool_ops` exposes link settings, pause state, ring sizes, statistics, and a composite register dump containing MAL, EMAC, and optional bridge register blocks.
- `emac_match` and `emac_driver` bind `"ibm,emac"`, `"ibm,emac4"`, and `"ibm,emac4sync"` platform devices.

## Control Flow

Module init builds a small boot-order list, registers MAL/ZMII/RGMII/TAH subdrivers, then registers the EMAC platform driver. Probe skips disabled nodes, allocates an Ethernet device, reads device-tree configuration, maps registers, waits for phandle dependencies, registers a COMMAC with MAL, attaches optional bridges, probes/configures the PHY, sets features and netdev callbacks, then registers the netdev.

Open allocates RX SKBs, initializes ring cursors, starts PHY polling or carrier for PHY-less links, configures EMAC registers, adds the COMMAC to MAL polling, enables MAL channels, enables EMAC TX/RX, and wakes the queue. TX maps an SKB into one descriptor for normal paths or multiple MAL-sized chunks for SG/gigabit paths, then kicks `tmr0`. MAL later calls `emac_poll_tx()` to reclaim completed descriptors. RX runs from MAL NAPI via `emac_poll_rx()`, validates descriptor status, handles copied small packets and multi-descriptor packets, updates checksum state, and submits a list to the stack.

Link polling reads PHY state, reconfigures EMAC on carrier transitions, and applies clock workarounds. Close stops polling and queues, disables channels and MAC directions, removes MAL polling, frees rings, and drops carrier. Remove detaches optional helpers, unregisters with MAL, and releases dependency references.

## Dependencies

The file depends on kernel netdev, ethtool, NAPI via MAL, DMA mapping, OF/platform APIs, MDIO/PHYLIB for newer device-tree PHY bindings, legacy MII helpers in `phy.c`, DCR/SDR access for SoC workarounds, and register definitions from `emac.h`, `mal.h`, `zmii.h`, `rgmii.h`, and `tah.h`.

## Integration Points

It is the integration hub for EMAC hardware with MAL DMA, optional ZMII/RGMII pin/MDIO bridges, optional TAH checksum acceleration, PHYLIB or legacy PHY probing, Linux netdev operations, ethtool diagnostics, and device-tree properties such as MAL channels, FIFO sizes, bridge phandles, PHY mode, MAC address, and SoC compatibility.

## Risks

The driver has delicate ordering among EMAC resets, MAL polling, link work, and descriptor ownership. DMA unmap calls are intentionally omitted for this 4xx DMA model, so porting to different DMA semantics would be risky. Shared MDIO and global `busy_phy_map` can misbehave on multi-ASIC systems or incomplete device trees. MTU changes and jumbo toggles reset live RX/TX paths and can drop partial packets. Hardware-specific clock and STACR polarity workarounds are compatibility-sensitive.

## Test/Build Signals

Build requires the IBM EMAC Kconfig options plus enabled bridge options when device-tree phandles require them. Probe logs should show EMAC instance, MAC address, optional SGMII notice, and detected PHY. Runtime signals include successful `ip link set up`, carrier transitions from link polling, TX/RX traffic, ethtool stats/register dumps, MII ioctls, MTU changes on gigabit devices, and absence of TX timeout/reset loops.
