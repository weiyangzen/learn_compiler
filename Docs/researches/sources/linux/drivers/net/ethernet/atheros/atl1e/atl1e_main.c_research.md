# Research: sources/linux/drivers/net/ethernet/atheros/atl1e/atl1e_main.c

## Purpose

`atl1e_main.c` is the main PCI/netdev implementation for the Atheros/Attansic L1E Ethernet driver. It owns device discovery and removal, net_device registration, open/close, DMA ring allocation, MAC/RX/TX/DMA configuration, interrupt and NAPI receive handling, transmit descriptor construction, link-change recovery, suspend/resume, shutdown, and PCI error recovery. It bridges Linux networking APIs to the hardware services and register definitions supplied by the atl1e driver headers.

## Important APIs and Data Structures

The file registers `atl1e_driver`, a `struct pci_driver` with probe/remove, PM, shutdown, and PCI error-handler callbacks. It registers `atl1e_netdev_ops`, providing `ndo_open`, `ndo_stop`, `ndo_start_xmit`, stats, multicast mode, MAC address, feature negotiation, MTU changes, MII ioctls, TX timeout, and optional netpoll.

Important adapter-owned structures referenced here include `struct atl1e_adapter`, `struct atl1e_hw`, `struct atl1e_tx_ring`, `struct atl1e_rx_ring`, `struct atl1e_rx_page_desc`, `struct atl1e_rx_page`, `struct atl1e_tpd_desc`, `struct atl1e_tx_buffer`, and hardware stats storage. The ring memory model uses one coherent DMA allocation split into the TX descriptor ring, RX page buffers, a TX completion mailbox/CMB word, and RX page write-offset words.

Key functions include `atl1e_probe`, `atl1e_remove`, `atl1e_open`, `atl1e_close`, `atl1e_up`, `atl1e_down`, `atl1e_configure`, `atl1e_intr`, `atl1e_clean`, `atl1e_clean_rx_irq`, `atl1e_xmit_frame`, `atl1e_tso_csum`, `atl1e_tx_map`, `atl1e_clean_tx_irq`, `atl1e_check_link`, and PM/error-recovery callbacks.

## Control Flow

Probe enables the PCI device, restricts DMA to 32 bits, requests BAR regions, allocates an Ethernet netdev, maps MMIO, installs MII/NAPI/timer hooks, checks module options, initializes software defaults, initializes PHY, resets hardware, reads the MAC address, initializes reset/link work items, and registers the netdev. Failure paths unwind PCI mapping, netdev allocation, regions, and device enablement.

Open initializes ring sizing, allocates coherent ring resources, requests the IRQ, and calls `atl1e_up`. `atl1e_up` initializes hardware, resets ring pointers, programs multicast/VLAN state, configures descriptor rings, timers, MTU, TXQ, RXQ, DMA, and SMB timers, clears the down flag, enables NAPI and interrupts, then triggers a manual interrupt to check link. Close calls `atl1e_down`, frees the IRQ, and releases ring resources.

Interrupt handling reads `REG_ISR`, ignores disabled or irrelevant interrupts, acknowledges by writing status with `ISR_DIS_INT`, handles PCIe PHY linkdown and DMA reset conditions by disabling interrupts and scheduling reset work, updates stats on SMB interrupts, schedules link work for GPHY/manual events, cleans TX completions immediately, and masks RX events before scheduling NAPI. NAPI receives packets from the active RX page by consuming receive-return status records, validating sequence numbers, filtering bad frames unless RXALL is enabled, copying payloads into new skbs, handling checksum and VLAN metadata, submitting via GRO, and recycling full pages back to hardware.

Transmit flow starts in `atl1e_xmit_frame`: it rejects down or empty skbs, computes descriptor needs, stops the queue if descriptors are short, prepares VLAN and Ethernet-type bits, applies TSO/checksum offload settings, DMA maps skb head/frags into one or more TPDs, marks the final descriptor EOP and skb ownership, then writes the producer index mailbox. TX completion unmaps DMA and consumes skbs up to the hardware consumer index.

Suspend closes the running interface, saves PCI state under PM, optionally programs WOL/magic/link-change wake, adjusts PHY advertisement for low-power wake, writes WOL and MAC control registers, forces PCIe receive-detect behavior, disables wake if not configured, powers down PHY as needed, frees IRQ for running interfaces, disables the PCI device, and enters the selected power state. Resume restores PCI power/state, reenables the device, clears WOL, re-requests IRQ if needed, resets hardware, brings the interface up if it was running, and reattaches the netdev. PCI error recovery detaches, downs the interface, disables the device, requests slot reset, reenables/reset, then brings traffic back.

## Dependencies

The file includes `atl1e.h`, which supplies the concrete structures, MMIO macros, descriptor definitions, feature constants, and prototypes used here. It depends heavily on Linux PCI, DMA mapping, netdevice, NAPI, ethtool, MII, VLAN, skb, timer, workqueue, interrupt, and power-management APIs. Hardware services such as `atl1e_init_hw`, `atl1e_reset_hw`, `atl1e_read_mac_addr`, `atl1e_read_phy_reg`, `atl1e_write_phy_reg`, `atl1e_phy_init`, and `atl1e_force_ps` are declared outside this file.

## Integration Points

The file integrates with PCI through `module_pci_driver`, `pci_device_id`, BAR mapping, DMA masks, IRQ allocation, PM callbacks, and PCI error handlers. It integrates with the kernel network stack through `register_netdev`, `net_device_ops`, NAPI, GRO, netdev feature negotiation, multicast lists, VLAN acceleration, MII ioctls, queue control, carrier state, watchdog timeout, and netpoll.

Hardware integration is via register writes to descriptor base registers, RX page valid/offset registers, queue controls, DMA controls, MAC controls, interrupt masks, WOL, and PHY/MDIO state. Workqueues and timers decouple reset and link/autonegotiation work from interrupt context.

## Risks

The driver copies received packet data from coherent RX pages into freshly allocated skbs, so RX pressure can drop packets when allocation fails and has performance cost. RX sequence mismatch is treated as fatal and schedules reset; sequence or offset bugs can cause reset loops. The TX mapping unwind paths are intricate and rely on ring pointer restoration, descriptor clearing, and correct map-type flags.

Interrupt masking relies on `irq_sem`, ISR disable bits, NAPI scheduling, and explicit reenable in polling; ordering mistakes can lose interrupts or reenable them while down. The coherent ring allocation packs several hardware-visible regions with alignment assumptions, making ring-size and offset calculations sensitive. The driver forces 32-bit DMA because the hardware shares high address bits, so attempts to relax that restriction would be risky.

Power management touches PHY advertisement, WOL state, PCI wake, MAC RX enablement, and PHY power-saving in a tightly ordered sequence. Regressions here can break wake, leave the PHY unconfigured after resume, or generate spurious link interrupts.

## Test and Build Signals

Build signals include successful compilation with `atl1e.h` definitions, PM and netpoll conditional paths, and no missing hardware-service symbols. Runtime signals include successful PCI probe and netdev registration, valid MAC address assignment, `ip link set up/down` without leaks, link-up/down carrier transitions, sustained TX/RX with NAPI, VLAN tag stripping/insertion, checksum and TSO operation, multicast/promiscuous/RXALL mode changes, MTU changes through reset, suspend/resume with and without WOL, and PCI error recovery callbacks returning expected results.
