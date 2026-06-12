# Research: sources/linux/drivers/net/ethernet/xilinx/xilinx_axienet_main.c

## Purpose
This file is the main platform netdev driver for Xilinx AXI Ethernet MACs. It binds OF compatibles `xlnx,axi-ethernet-*`, maps MAC and DMA resources, configures clocks, checksum offload, jumbo/VLAN options, MDIO/phylink/PCS, and exposes the device as a Linux Ethernet interface. It supports both an in-driver AXI DMA descriptor-ring path and a dmaengine-backed path selected by the presence of the `dmas` device-tree property.

## Important APIs and Data Structures
- `struct axienet_local` is the private state shared with `xilinx_axienet.h` and the MDIO helper file; this file fills fields for MMIO bases, DMA resources, NAPI, phylink, stats, coalescing, and descriptor rings.
- `struct axidma_bd` is the legacy AXI DMA descriptor format used for Tx/Rx rings; helper functions handle 32-bit versus 64-bit descriptor addresses.
- `struct skbuf_dma_descriptor` backs the dmaengine mode skb rings and stores skb, scatterlist, DMA address, descriptor, and SG length.
- `axienet_netdev_ops` and `axienet_netdev_dmaengine_ops` provide the Linux netdev entry points for open, stop, transmit, MTU, stats, MAC address, ioctl, and multicast programming.
- `axienet_ethtool_ops` exposes driver info, register dumps, ring sizing, coalescing, pause/link settings, hardware counters, pause stats, MAC stats, control stats, and RMON stats.
- `axienet_phylink_ops` and `axienet_pcs_ops` connect the MAC to phylink and optional SGMII/1000Base-X PCS management.

## Control Flow
`axienet_probe()` allocates the netdev, enables clocks, maps MAC registers, detects features from hardware and device tree, chooses legacy DMA or dmaengine, configures DMA masks/NAPI, sets the MAC address, initializes coalescing defaults, registers the MDIO bus, creates phylink, optionally attaches PCS, and registers the netdev. `axienet_open()` locks MDIO around reset, resets/configures the MAC, connects and starts phylink, starts stats work, and initializes either dmaengine channels or legacy DMA IRQ/NAPI handling. Legacy transmit maps skb fragments into a descriptor chain, writes the AXI DMA tail pointer, and later frees descriptors from Tx NAPI after IRQ completion. Legacy receive drains completed Rx descriptors in NAPI, refills buffers, updates checksums/stats, and advances the Rx tail pointer. Dmaengine mode submits SG descriptors and handles Tx/Rx completion in dma callbacks. `axienet_stop()`, remove, shutdown, suspend, and resume unwind those pieces and disable the MAC.

## Dependencies
The driver depends on Linux platform/OF infrastructure, `net_device`, ethtool, phylink/PHYLIB, OF MDIO, clock APIs, DMA mapping, dmaengine and Xilinx DMA APIs, NAPI, DIM, and register definitions from `xilinx_axienet.h`. Device-tree properties such as `phy-mode`, `xlnx,txcsum`, `xlnx,rxcsum`, `xlnx,rxmem`, `xlnx,switch-x-sgmii`, `axistream-connected`, `dmas`, `pcs-handle`, and MAC address properties directly influence behavior.

## Integration Points
This file calls `axienet_mdio_setup()` and `axienet_mdio_teardown()` from `xilinx_axienet_mdio.c`. It integrates with the kernel networking stack through `register_netdev()`, phylink for link state and pause negotiation, ethtool for diagnostics and tuning, and NAPI for interrupt mitigation. Legacy DMA IRQs come from either the Ethernet node or an `axistream-connected` DMA node; dmaengine mode obtains named channels `tx_chan0` and `rx_chan0`.

## Risks
The file contains two Tx/Rx data paths with different ownership and teardown rules, so fixes must preserve both legacy DMA rings and dmaengine mode. Reset also resets MDIO, requiring the explicit MDIO lock discipline around hardware reset. Descriptor ownership is sensitive to memory barriers, DMA mapping/unmapping, and 64-bit descriptor address detection. Optional Ethernet core IRQs, optional PCS, and older device-tree compatibility paths increase probe complexity. Hardware stats are reset-sensitive and protected with mutex/seqcount state that must stay consistent across resets and periodic refresh work.

## Test and Build Signals
Build coverage is controlled by the Xilinx Ethernet Kconfig/Makefile outside this work item and requires the AXI Ethernet header plus networking, PHY, OF, DMA, and clock APIs. Useful runtime signals are probe logs for clocks, DMA mode, MAC address, MDIO registration, PCS handle, and optional Ethernet core IRQ. Functional testing should cover `ip link set up/down`, traffic in both Tx/Rx directions, MTU changes while down, ethtool register/stats/coalescing queries, phylink link changes, suspend/resume, and fault paths such as DMA reset timeout or IRQ error handling.
