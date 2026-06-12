# Research: sources/linux/drivers/net/ethernet/xscale/ixp4xx_eth.c

## Purpose
This file implements the Intel IXP4xx Ethernet netdev driver. It manages NPE firmware engines, queue-manager queues, descriptor pools, MDIO registration, PHY connection, Tx/Rx packet flow, multicast filtering, MTU changes, and optional IXP46x hardware timestamping.

## Important APIs and Data Structures
- `struct eth_plat_info` stores OF-derived hardware configuration: Rx queue, Tx-ready queue, MAC address, NPE ID, and MDIO ownership.
- `struct eth_regs` maps the Ethernet MAC MMIO registers for Tx/Rx control, MDIO, multicast filters, hardware address, and core control.
- `struct port` is the per-netdev private state, including MMIO registers, optional time-sync registers/PHC index, NPE pointer, NAPI state, descriptor tables, buffer tables, firmware version, and timestamp flags.
- `struct desc` is the NPE queue descriptor format, with endian-specific layout for packet length, buffer length, DMA address, flags, VLAN, QoS, and address fields.
- `ixp4xx_netdev_ops` supplies open, close, MTU change, transmit, multicast, PHY ioctl, MAC address, validation, and hardware timestamp get/set hooks.
- `ixp4xx_ethtool_ops` exposes driver info, PHY link settings, link state, and timestamping capabilities.

## Control Flow
`ixp4xx_eth_probe()` parses OF NPE and queue handles, registers MDIO if this port owns it, defers until MDIO exists, allocates the netdev, maps registers, requests the NPE, resets the MAC core, connects the PHY, and registers the netdev. `eth_open()` loads NPE firmware if needed, programs RX queue QoS entries, sets MAC/firewall/MTU state through NPE messages, requests hardware queues, initializes DMA descriptors and RX buffers, starts PHY, writes MAC control registers, populates Tx-ready and Rx-free queues, enables NAPI and queue interrupts, and starts the netdev queue. `eth_poll()` drains the Rx queue under NAPI, swaps or copies buffers depending on endian mode, applies Rx hardware timestamps, updates stats, and returns descriptors to the Rx-free queue. `eth_xmit()` obtains a Tx descriptor, maps/copies the skb buffer, queues it to the NPE Tx queue, handles Tx timestamp polling, and stops the queue when Tx-ready descriptors run low. `eth_txdone_irq()` drains the shared Tx-done queue, unmaps/frees buffers, updates stats, returns descriptors to each port's Tx-ready queue, and wakes queues. `eth_close()` disables interrupts/NAPI, drains queues using loopback if needed, stops PHY, destroys descriptor resources, and releases queues.

## Dependencies
The driver depends on ARM IXP4xx platform support, NPE firmware APIs, queue-manager APIs, DMA mapping/pools, OF and OF MDIO, PHYLIB, netdev/skb APIs, ethtool timestamp APIs, PTP packet classification, and `ixp46x_ts.h`. Kconfig selects `PHYLIB`, `OF_MDIO`, and `NET_PTP_CLASSIFY`.

## Integration Points
Device tree supplies NPE and queue-manager phandles, optional child `mdio`, and MAC address. MDIO is a singleton bus shared across ports through global `mdio_bus` and `mdio_regs`. NPE instances are tracked in `npe_port_tab` for shared Tx-done demultiplexing. Hardware timestamping integrates with `ptp_ixp46x.c` through `ixp46x_ptp_find()` and reports PHC support through ethtool `get_ts_info`. PHY state is managed through `of_phy_get_and_connect()`, `phy_start()`, and `phy_stop()`.

## Risks
The driver has global resources (`mdio_bus`, `dma_pool`, `ports_open`, Tx-done queue, and NPE port table) shared by multiple ports, so open/close ordering is important. Queue descriptor indices are derived from physical addresses and guarded by `BUG_ON()`, making corrupted queue entries fatal. The close path relies on bounded polling and loopback packet injection to drain NPE-owned buffers. Non-big-endian builds allocate/copy byte-swapped buffers, creating separate DMA lifetime rules from big-endian skb ownership. Hardware timestamping only handles PTP v1 IPv4/UDP packet matching and polls Tx timestamp readiness up to 100 microseconds.

## Test and Build Signals
Build requires IXP4xx ARM platform symbols, NPE and queue-manager support, OF, PHYLIB, and optional PTP support. Runtime signals include NPE firmware version in ethtool, MDIO registration, PHY connection logs, queue allocation failures, NPE message errors, and PHC index reporting. Tests should cover multiple ports, first/last port open-close, traffic in both endian configurations if possible, MTU changes while up/down, multicast/promiscuous filters, PHY link changes, PTP timestamp enable/get paths, and teardown after partial probe failures.
