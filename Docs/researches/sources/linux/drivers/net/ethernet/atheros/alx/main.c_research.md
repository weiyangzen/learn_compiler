# Research: sources/linux/drivers/net/ethernet/atheros/alx/main.c

## Purpose
This file is the main PCI/netdev implementation for the Qualcomm Atheros ALX AR816x/AR817x PCIe Ethernet driver. It manages PCI probe/remove, DMA rings, NAPI, interrupts, TX/RX data paths, link/reset work, MDIO ioctl plumbing, stats, PM, and PCI error recovery.

## Important APIs/Data Structures
- `alx_netdev_ops` exposes open, stop, transmit, stats, RX mode, MAC address, MTU, ioctl, timeout, feature fixup, and optional polling.
- `alx_probe()` and `alx_remove()` implement PCI driver lifetime.
- `alx_pci_tbl` binds ATTANSIC/Qualcomm device IDs and quirks.
- Ring structures from `alx.h` and descriptors from `hw.h` drive TX/RX DMA.
- Work items `link_check_wk` and `reset_wk` serialize link and reset handling under `alx->mtx`.

## Control Flow
Probe enables the PCI device, configures DMA masks, requests BARs, maps MMIO, allocates a multi-queue netdev, initializes software defaults, resets PCIe/PHY/MAC, sets speed/duplex advertisement, loads MAC address, initializes MDIO info, creates work items, and registers the netdev. Open chooses MSI-X or MSI/INTx, allocates NAPI structures and coherent descriptor memory, configures hardware, requests IRQs, initializes rings, enables interrupts, starts queues, and schedules link check. TX selects a queue, validates descriptor availability, prepares TSO or checksum metadata, maps skb head/frags into TPDs, updates the producer register, and stops queues near exhaustion. RX NAPI consumes updated RRDs, validates descriptor correspondence, unmaps RFD buffers, sets checksum state, delivers via GRO, and refills RX buffers. Interrupt handlers ack/mask source bits, schedule NAPI, link checks, or reset work. Stop/free paths tear down IRQs, work, hardware, rings, NAPI, and PCI resources.

## Dependencies
The file depends on Linux PCI, netdevice, NAPI, DMA mapping, MSI/MSI-X/INTx interrupts, MDIO ioctl support, IPv4/IPv6 checksum helpers, VLAN and CRC helpers, PM, PCI error recovery, and local `alx.h`, `hw.h`, and `reg.h`.

## Integration Points
`hw.c` provides reset, PHY, MAC, flow-control, stats, and MMIO helper behavior. `ethtool.c` provides `alx_ethtool_ops`. User-facing integration is through PCI IDs, netdev operations, ethtool, MII ioctls, suspend/resume, and AER-style PCI error callbacks.

## Risks
Descriptor allocation must fit a single 4 GB physical range because the hardware has one high-address register. RX refill has a hardware workaround for problematic DMA addresses near page offset `0xfc0`. Multi-vector fallback from MSI-X to MSI/legacy reallocates resources and must avoid programming descriptors twice. Reset/link work must coordinate with NAPI, IRQ masking, PM, and PCI recovery to avoid races. TSO/checksum descriptor programming is sensitive to skb layout and GSO type.

## Test/Build Signals
Build requires `CONFIG_ALX`, PCI, MDIO, and CRC32 support. Runtime signals include PCI probe by supported IDs, successful netdev registration, interrupt mode negotiation, link up/down messages, TX/RX traffic with checksum/TSO, ethtool stats, MTU changes, suspend/resume, TX timeout reset, and PCI error recovery callbacks.
