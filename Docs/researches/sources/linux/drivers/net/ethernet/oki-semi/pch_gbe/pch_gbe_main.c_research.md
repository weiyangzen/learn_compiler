# Research: sources/linux/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_main.c

## Purpose
`pch_gbe_main.c` is the core PCI Ethernet driver for Intel EG20T PCH and compatible OKI/Rohm Gigabit Ethernet controllers. It owns PCI probe/remove, netdev operations, MAC register programming, DMA descriptor rings, NAPI polling, interrupt handling, watchdog link maintenance, hardware timestamp handling, power management, PCI error recovery, and platform quirks.

## Important APIs/Data Structures
The file operates on `struct pch_gbe_adapter`, `struct pch_gbe_hw`, `struct pch_gbe_tx_ring`, `struct pch_gbe_rx_ring`, and descriptor/buffer types from `pch_gbe.h`. Key exported internal functions are `pch_gbe_up`, `pch_gbe_down`, `pch_gbe_reinit_locked`, `pch_gbe_reset`, `pch_gbe_setup_tx_resources`, `pch_gbe_setup_rx_resources`, `pch_gbe_free_tx_resources`, `pch_gbe_free_rx_resources`, `pch_gbe_update_stats`, `pch_gbe_mac_force_mac_fc`, and `pch_gbe_mac_ctrl_miim`.

The installed `net_device_ops` provide open/stop, start_xmit, set MAC, TX timeout, MTU change, feature changes, MII ioctl, RX mode, optional netpoll, and hardware timestamp get/set. The PCI driver table matches Intel, Rohm ML7223, and Rohm ML7831 devices, with a MinnowBoard-specific private-data entry.

## Control Flow
Probe enables PCI, configures DMA mask, maps BAR1, allocates the netdev and adapter, optionally runs platform init, finds the PTP companion device, installs netdev/NAPI/ethtool/features, reads and resets MAC state, initializes software state and PHY discovery, validates module options, configures WOL defaults, resets hardware, registers the netdev, and leaves carrier/queue stopped until open.

Open allocates TX and RX descriptor rings, powers up the PHY, and calls `pch_gbe_up`. Bring-up programs multicast filters, TX/RX control, descriptor base/size registers, requests an IRQ vector, allocates a coherent RX buffer pool, preallocates TX skbs and RX buffers, enables RX DMA/MAC, starts the watchdog, enables NAPI and interrupts, and starts the queue. Stop/down disables NAPI/IRQs, deletes the watchdog, stops carrier/queue, cleans rings, frees the RX buffer pool, powers down the PHY if WOL does not need it, and frees descriptor resources.

TX starts in `pch_gbe_xmit_frame`, which checks descriptor availability and queues the skb through `pch_gbe_tx_queue`. That function prepares frame control flags, handles checksum corner cases for short packets, copies data into a preallocated DMA skb with two-byte padding after the Ethernet header, maps it, writes the TX descriptor, updates the software descriptor pointer register, triggers timestamp matching, and frees the original skb. RX is handled in `pch_gbe_clean_rx` during NAPI: completed descriptors are unmapped, errors update stats, good packets are copied from the coherent RX pool into skbs, timestamps and checksum status are set, and packets are submitted with GRO. TX completions are reclaimed in `pch_gbe_clean_tx`, which unmaps buffers, updates stats, resets descriptor state, and wakes the queue.

## Dependencies
This file depends on PCI managed resource APIs, DMA mapping/coherent allocation, netdev/NAPI/GRO, MII helpers, PTP classification and PCH PTP clock integration, GPIO descriptors for the MinnowBoard reset quirk, timers, workqueues, PM callbacks, PCI AER-style error handlers, and PHY helpers from `pch_gbe_phy.c`.

## Integration Points
It is the hub for the PCH GbE module. `pch_gbe_ethtool.c` calls its up/down/reset/ring/stat helpers. `pch_gbe_param.c` mutates adapter defaults before final reset. `pch_gbe_phy.c` uses `pch_gbe_mac_ctrl_miim` and platform private data. Kconfig selects PTP and MII support required by the timestamp and ioctl paths. Runtime integration reaches the networking stack through `register_netdev`, PCI through `module_pci_driver`, and PM/error recovery through driver callbacks.

## Risks
The driver copies packet data in both directions and uses preallocated buffers, so length, padding, MTU, and DMA ownership bugs can be costly. Ring cleanup has special scanning logic when descriptors appear clean while the queue is filling, which should be treated carefully. The IRQ request path allocates vectors but only `free_irq`/`pci_free_irq_vectors` behavior should be verified in the local code before edits. Hardware timestamp matching parses packet contents and depends on PTP companion state. Power management and WOL keep some hardware paths active and must coordinate with PHY power. The MinnowBoard GPIO lookup is platform-specific and tied to a PCI device ID string.

## Test/Build Signals
Build signals include successful compilation with PCI, MII, PTP_1588_CLOCK_PCH, NET_PTP_CLASSIFY, GPIO, and PM combinations. Runtime smoke tests should cover probe, valid and invalid MAC address behavior, open/close, ping traffic, RX/TX stats, NAPI interrupt moderation, MTU changes through all supported buffer sizes, checksum offload toggling, ethtool ring resizing, WOL suspend/resume, TX timeout reset work, PCI error recovery callbacks, and PTP hardware timestamp get/set.
