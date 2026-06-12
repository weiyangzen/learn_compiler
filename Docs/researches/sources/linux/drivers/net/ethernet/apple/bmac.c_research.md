# Research: sources/linux/drivers/net/ethernet/apple/bmac.c

## Purpose
Implements the PowerMac Big Mac Ethernet controller driver for macio-based Apple systems, including BMAC and BMAC+ variants. It binds Open Firmware macio devices, maps controller and DBDMA resources, registers a `net_device`, and owns transmit, receive, multicast, suspend/resume, and teardown behavior.

## Important APIs/Data Structures
`struct bmac_data` is the private driver state: DBDMA register mappings, TX/RX command rings, SKB rings, software TX queue, macio device pointer, ring cursors, multicast hash state, timeout timer, and spinlock. Netdev entry points are wired through `bmac_netdev_ops`; ethtool exposes link state through `bmac_ethtool_ops`. Low-level helpers include `bmread`, `bmwrite`, `dbdma_reset`, `dbdma_continue`, SROM accessors, MIF PHY accessors, and ring setup helpers.

## Control Flow
`bmac_init` allocates a shared emergency RX buffer and registers `bmac_driver`. `bmac_probe` validates three MMIO/IRQ resources, reads the MAC address, maps BMAC and DBDMA regions, allocates command rings inside private storage, requests interrupts, and registers the netdev. `bmac_open` resets/enables hardware, initializes rings, starts the chip, enables interrupts, and sends a dummy packet to unstick reception. TX packets enqueue through `bmac_output`, drain via `bmac_start`, and program DBDMA in `bmac_transmit_packet`. RX and TX DMA interrupts recycle descriptors, update stats, deliver packets, and wake queues. Timeout recovery disables MAC/DMA, resets hardware, drops or restarts the stalled TX descriptor, and re-enables RX/TX.

## Dependencies
Depends on PowerPC/macintosh kernel infrastructure: macio, Open Firmware properties, DBDMA, `pmac_call_feature`, bit-reversed SROM/MAC handling, MMIO endian helpers, timers, spinlocks, and the network core.

## Integration Points
Open Firmware match entries bind `bmac` and compatible `bmac+`. The driver uses `netdev_priv`, `register_netdev`, `netif_rx`, `netif_wake_queue`, multicast list APIs, and PM callbacks under `CONFIG_PM`.

## Risks
DMA uses historical `virt_to_bus`/`bus_to_virt` assumptions and DBDMA command memory embedded in private storage. RX fallback to a global emergency buffer can drop data under allocation pressure. Interrupt, timer, and open/close paths share ring state and require lock discipline. Hardware quirks include the dummy TX packet needed before RX works and bit-reversed address sources.

## Test/Build Signals
Build coverage requires the Apple macio/PowerPC network configuration that selects this driver. Runtime signals include successful probe messages, netdev registration, IRQ request success, carrier/link reporting via ethtool, packet counters changing, multicast mode changes, suspend/resume survival, and absence of TX timeout reset messages.
