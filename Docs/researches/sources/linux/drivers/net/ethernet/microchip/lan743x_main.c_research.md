# Research: sources/linux/drivers/net/ethernet/microchip/lan743x_main.c

## Purpose

This file is the core LAN743x PCIe Ethernet driver. It handles PCI enablement, CSR mapping and reset, interrupt setup, MDIO/SGMII access, MAC and RFE setup, DMA TX/RX rings, NAPI, phylink integration, net_device operations, probe/remove/shutdown, and suspend/resume Wake-on-LAN programming.

## Important APIs/Data Structures

- `lan743x_csr_read()` and `lan743x_csr_write()` are the central MMIO CSR accessors used throughout the driver and by ethtool code.
- Interrupt flow is represented by `struct lan743x_intr` and `struct lan743x_vector` from the header, with handlers for shared, TX, RX, software, and PTP interrupts.
- TX uses `struct lan743x_tx`, `struct lan743x_tx_descriptor`, and `struct lan743x_tx_buffer_info` rings with DMA mapping, checksum offload, TSO extension descriptors, and optional PTP timestamp requests.
- RX uses `struct lan743x_rx`, `struct lan743x_rx_descriptor`, and `struct lan743x_rx_buffer_info` rings with NAPI polling, skb assembly through `frag_list`, checksum status, and optional RX timestamp extension descriptors.
- `lan743x_phylink_mac_ops` integrates MAC configuration, link up/down, and EEE LPI with phylink.
- `lan743x_netdev_ops` exports open, stop, transmit, ioctl, multicast, MTU, stats, MAC address, and timestamp operations.
- `lan743x_pcidev_driver` registers the PCI driver and supported device IDs.

## Control Flow

Probe allocates a multiqueue netdev, initializes PCI memory access, maps CSR space, validates and resets the device, resets PHY, initializes hardware blocks, registers the MDIO bus, assigns netdev and ethtool ops, creates phylink, and registers the netdev.

Open enables interrupts, starts MAC, connects phylink, opens PTP, enables RFE RSS, opens each RX ring, then opens each TX ring. Close reverses that order: TX rings, RX rings, PTP, phylink, MAC, and interrupts.

TX maps skb data and fragments into descriptors under `ring_lock`, optionally reserves PTP timestamping, handles TSO via an extension descriptor, writes the hardware tail, and cleans completed descriptors from TX NAPI after IOC interrupts.

RX allocates and maps a full ring of skbs, starts the RX DMAC channel and FIFO, and processes completed descriptors in NAPI. It replaces consumed buffers, assembles multi-buffer packets, handles timestamp extension descriptors, trims FCS, applies checksum status, and submits packets through GRO.

Interrupt initialization tries MSI-X first, then MSI, then legacy IRQ. It maps shared and per-channel vectors depending on available vector count and hardware auto-clear/set support.

Suspend shuts down the PCI device path, clears wake status, programs MAC/PHY WOL filters if requested, saves PCI11x1x reset-protection config, and enters PCI sleep. Resume restores PCI state, reinitializes hardware, clears wake status, and reopens the netdev if it was running.

## Dependencies

The file depends on Linux PCI, netdevice, etherdevice, DMA mapping, NAPI, PHY/phylink, MDIO, device tree, CRC, timestamping, rtnetlink, iopoll, and Microchip PTP/GPIO helpers included through `lan743x_main.h`. It includes `lan743x_ethtool.h` to attach ethtool operations.

## Integration Points

- PCI device IDs include LAN7430, LAN7431, A011, and A041.
- ethtool integration is assigned during probe.
- PTP integration calls `lan743x_ptp_*` helpers for init/open/close, ISR, latency, TX timestamp completion, and hwtstamp netdev ops.
- phylink owns link mode negotiation and PHY attachment, while the driver programs MAC speed, duplex, flow control, SGMII/BASE-X mode, and EEE.
- RFE/RSS programming integrates multicast filtering, perfect filters, checksum offload, and RSS hash/indirection registers exposed by ethtool.

## Risks

- DMA ring correctness depends on descriptor ownership, memory barriers, head writeback, and tail updates; missed ordering can corrupt TX/RX.
- Error unwinding in open/probe is complex and must close only initialized rings and subsystems.
- Multi-buffer RX assembly intentionally tolerates extra buffers and trims at the final length; bugs here can leak skbs or deliver malformed frames.
- PCI11x1x paths add SGMII, HS system locks, more TX channels, more vectors, and resume reset-protection behavior, increasing variant-specific risk.
- Interrupt behavior differs across A0 and newer hardware because auto set/clear support changes status and enable handling.
- WOL filter programming uses fixed mask slots and CRCs; option combinations must avoid overflowing the available wake-filter entries.

## Test/Build Signals

Build signals include successful compilation with PCI, phylink, MDIO, PTP helper prototypes, and ethtool ops. Runtime signals include successful PCI probe and netdev registration, working open/close cycles, IRQ self-test, TX/RX traffic on all configured queues, RSS table access, multicast filter updates, MTU changes up to `LAN743X_MAX_FRAME_SIZE`, phylink mode changes across RGMII/MII/GMII/SGMII/BASE-X, PTP timestamping, suspend/resume with WOL, and clean remove/shutdown.
