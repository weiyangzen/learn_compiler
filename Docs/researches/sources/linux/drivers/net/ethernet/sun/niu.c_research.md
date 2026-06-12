# Research: sources/linux/drivers/net/ethernet/sun/niu.c

## Purpose

`niu.c` implements the Linux `niu` Ethernet driver for Sun/Oracle Neptune/NIU network hardware. It is a complete netdevice driver: it discovers PCI or SPARC Open Firmware devices, derives immutable per-port and shared-board configuration, initializes PHY/SERDES/MAC/RX/TX/classifier hardware, registers a `struct net_device`, and services packet I/O through NAPI, DMA rings, interrupts, ethtool, timers, and reset work.

The file supports both PCI-attached Atlas-style adapters and SPARC64 platform NIU devices. It abstracts DMA mapping through `struct niu_ops`, maintains shared multi-port board state in a `struct niu_parent`, and configures each port according to detected VPD/SPROM/OF properties and MDIO-discovered PHY layout.

## Important APIs and Data Structures

- Linux driver entry points:
  - `module_init(niu_init)` and `module_exit(niu_exit)` register/unregister the PCI driver and, on SPARC64, the OF platform driver.
  - `struct pci_driver niu_pci_driver` binds PCI vendor/device IDs and uses `niu_pci_init_one()` / `niu_pci_remove_one()`.
  - `struct platform_driver niu_of_driver` binds OF nodes compatible with `SUNW,niusl` and uses `niu_of_probe()` / `niu_of_remove()`.
  - `SIMPLE_DEV_PM_OPS(niu_pm_ops, niu_suspend, niu_resume)` provides suspend/resume support for PCI devices.

- Netdevice API:
  - `struct net_device_ops niu_netdev_ops` exposes `ndo_open`, `ndo_stop`, `ndo_start_xmit`, `ndo_get_stats64`, `ndo_set_rx_mode`, `ndo_set_mac_address`, `ndo_tx_timeout`, and `ndo_change_mtu`.
  - `struct ethtool_ops niu_ethtool_ops` exposes driver info, link settings, EEPROM reads, statistics, RX flow classification, RX hash fields, LED identification, and ring count.
  - `niu_alloc_and_init()` allocates `alloc_etherdev_mq(sizeof(struct niu), NIU_NUM_TXCHAN)`, initializes the private `struct niu`, sets the device owner pointers, spinlock, reset work, and port number.

- Driver-private structures used throughout this file:
  - `struct niu` is the per-port device state. The file uses it for register bases, port number, flags, PHY and link configuration, DMA operations, parent pointer, RX/TX rings, LDGs, NAPI objects, timers, reset work, statistics, and VPD/SPROM data.
  - `struct niu_parent` is shared board/chip state across ports. It holds port topology, channel splits, RDC table assignments, LDG mappings, TCAM data, flow keys, per-port pointers, a sysfs backing platform device, and a lock.
  - `struct rx_ring_info` owns an RX DMA channel, receive block ring (RBR), receive completion ring (RCR), mailbox, page hash table, refill counters, thresholds, and RX statistics.
  - `struct tx_ring_info` owns a TX DMA channel, descriptor ring, mailbox, `tx_buff_info` array, producer/consumer state, mark frequency, and TX statistics.
  - `struct niu_ldg` represents a logical device group interrupt source and embeds a `struct napi_struct`.
  - `struct niu_link_config`, `struct niu_phy_ops`, and `struct niu_phy_template` drive PHY/SERDES initialization and link polling.
  - `union niu_page` aliases `struct page.mapping` as a `next` pointer for the RX page hash chain. `niu_init()` has a `BUILD_BUG_ON()` to ensure the alias matches the `struct page` layout.

- Hardware access helpers:
  - `nr64()` / `nw64()` access global registers.
  - `nr64_mac()` / `nw64_mac()` access the selected MAC register window.
  - `nr64_ipp()`, `nr64_pcs()`, and `nr64_xpcs()` access IPP, PCS, and XPCS register windows.
  - Wait helpers such as `niu_wait_bits_clear()`, `niu_set_and_wait_clear()`, `niu_set_and_wait_clear_mac()`, and `niu_set_and_wait_clear_ipp()` encapsulate polling with bounded retries and error logging.

## Control Flow

Probe begins through either `niu_pci_init_one()` or `niu_of_probe()`. Both allocate the netdevice with `niu_alloc_and_init()`, obtain or create shared parent state with `niu_get_parent()`, map registers, set feature flags, assign netdev and ethtool ops, and call `niu_get_invariants()`. The PCI path validates PCI resources, enables PCIe, configures DMA masks, maps BAR 0, and uses `niu_pci_ops`. The SPARC OF path reads OF resources, maps multiple register windows, and uses physical-address DMA helpers in `niu_phys_ops`.

`niu_get_invariants()` is the central discovery path. It tries OF properties first, then PCI VPD, then SPROM fallback. It initializes per-port MAC/IPP/PCS offsets, validates the port, probes or derives port topology with `niu_probe_ports()`, initializes LDG/NAPI mappings with `niu_ldg_init()`, initializes classifier software state and link defaults, chooses PHY operations with `niu_determine_phy_disposition()`, and performs initial link setup through `niu_init_link()`.

Opening the interface through `niu_open()` allocates RX/TX channels, masks interrupts, requests IRQs, enables NAPI, initializes hardware under `np->lock`, enables interrupts, starts TX queues, optionally forces carrier for loopback, and starts the link timer. Hardware initialization in `niu_init_hw()` proceeds in a strict order: TXC setup, TX channel setup, RX channel setup, classifier setup, ZCP setup, IPP setup, then MAC setup. Error paths unwind initialized blocks in reverse order.

Packet transmit enters `niu_start_xmit()`. The function selects a TX ring from `skb_get_queue_mapping()`, checks descriptor availability, pads and reserves headroom, pushes a `tx_pkt_hdr`, computes offload flags with `niu_compute_tx_flags()`, maps the linear skb and each fragment through `np->ops`, fills descriptors with `niu_set_txd()`, updates producer/wrap state, kicks hardware via `TX_RING_KICK`, and stops or wakes the netdev queue based on ring space. Completion is handled by TX interrupt/NAPI flow through `niu_txchan_intr()`, `niu_poll_core()`, `niu_tx_work()`, and `release_tx_packet()`.

Packet receive is NAPI-driven. `niu_interrupt()` reads `LDSV0/1/2`; slowpath status triggers error handlers, while fastpath status masks the RX/TX LDNs, records vectors in the LDG, and schedules NAPI. `niu_poll()` calls `niu_poll_core()`, which runs `niu_rx_work()` for matching RX channels and `niu_tx_work()` for matching TX channels. `niu_rx_work()` reads RCR queue length, processes packets with `niu_process_rx_pkt()`, refills RBR pages with `niu_rbr_refill()`, writes consumed counters back to hardware, and occasionally syncs discard counters. `niu_process_rx_pkt()` finds DMA pages via the RX page hash, appends page frags to an skb, extracts the hardware RX header, sets checksum and RX hash metadata, records queue and protocol, and submits with `napi_gro_receive()`.

Link management is split between initialization and polling. PHY/SERDES setup is selected from `struct niu_phy_ops` templates; implementations include 10G/1G SERDES, NIU-specific SERDES, 10G fiber/copper, 1G fiber/copper, hotplug PHYs, Broadcom 8704/8706, and Marvell 88x2011 handling. `niu_timer()` calls `niu_link_status()`, updates carrier state and LEDs through `niu_link_status_common()`, and reschedules itself at a shorter interval while carrier is down.

Shutdown flows include `niu_close()`, `niu_full_shutdown()`, `niu_stop_hw()`, suspend, remove, MTU changes, and reset work. `niu_reset_task()` stops netif/NAPI/timer, stops hardware, rebuilds ring buffer state with `niu_reset_buffers()`, reinitializes hardware, restarts timer/NAPI/queues, and re-enables interrupts if initialization succeeds.

## Dependencies

This file depends heavily on Linux networking, PCI, DMA, OF, NAPI, ethtool, timer, workqueue, interrupt, skb, MII/MDIO, and kernel memory APIs. Important included kernel headers include `linux/netdevice.h`, `linux/ethtool.h`, `linux/etherdevice.h`, `linux/pci.h`, `linux/dma-mapping.h`, `linux/interrupt.h`, `linux/platform_device.h`, `linux/of.h`, `linux/mii.h`, and protocol headers for IPv4, IPv6, VLAN, and Ethernet.

The file also depends on the local `"niu.h"` for register offsets, bit definitions, constants, and private structure declarations. This report does not inspect that header because the work item restricts research to the listed source file.

Hardware-facing dependencies include:

- 64-bit MMIO register access and per-block register windows.
- MDIO and MII transactions via `MIF_FRAME_OUTPUT`.
- PCI VPD/SPROM EEPROM access through ESPC registers.
- DMA-coherent ring/mailbox allocations and streaming mappings.
- Platform-specific physical DMA helpers for SPARC64 NIU devices.
- Interrupt grouping through LDG/LDN/SID registers and optional MSI-X.

## Integration Points

- Network stack integration is through `register_netdev()`, NAPI polling, multi-queue TX/RX configuration, `netif_carrier_*`, `netif_tx_*`, GRO receive, checksum offload flags, RX hash metadata, multicast/unicast filtering, MTU bounds, and rtnl stats.
- Ettool integration exposes link settings, EEPROM contents, private stats, LED blinking, RX flow classifier rules backed by TCAM, and RX hash field controls backed by hardware flow keys.
- Sysfs integration creates a synthetic `"niu-board"` platform device per shared parent and exposes read-only attributes for `port_phy`, `plat_type`, channel splits, and port count. Per-port devices are linked as `portN`.
- PCI integration handles device enablement, region reservation, PCIe capability checks, DMA mask setup, MSI-X selection, BAR mapping, driver data, save state, and remove cleanup.
- OF/platform integration handles SPARC64 device-tree properties, fixed interrupt setup from firmware, direct physical DMA helpers, OF ioremap, and platform driver registration.
- Hardware classifier integration uses VLAN tables, TCAM, hash tables, flow keys, class codes, and RDC tables to steer packets to RX DMA channels or discard them.
- Reset and error integration connects TX timeout, fatal RX/TX/core/MAC/MIF interrupt paths, and reset work scheduling.

## Risks

- RX page tracking deliberately aliases `struct page.mapping` through `union niu_page`; the file guards the offset at module init, but this remains a fragile dependency on page layout and page API behavior.
- Many hardware operations are bounded polling loops returning `-ENODEV` on timeout. Timing-sensitive register behavior, firmware setup, or PHY quirks can cause probe/open/link failures.
- Shared parent state spans multiple ports and uses both a mutex and spinlock. Correctness depends on consistent locking around LDG maps, TCAM state, flow keys, channel partitions, and port references.
- `niu_txc_set_imask()` computes and updates `val` but does not write it back in this file, which looks suspicious when compared with other register update helpers.
- `show_txchan_per_port()` calls `__show_chan_per_port(..., 1)`, the same selector as RX, so the sysfs TX channel attribute appears to print RX channel counts.
- TCAM valid-entry accounting is updated through `np->clas.tcam_valid_entries`, while TCAM entries live under the shared parent. Any mismatch between per-port classifier state and shared TCAM state can affect ethtool rule counts.
- IPv6 RX flow rule get/add paths explicitly return `-EINVAL` as not implemented even though IPv6 class mappings and flow types are present.
- Error handling in TX mapping has multiple partial-map paths. It unmaps already mapped fragments and the linear mapping, but ring bookkeeping correctness depends on `prod` and `tx_buffs` state remaining consistent after failures.
- Reset paths reuse existing RX pages and reconstruct RBR descriptors from the page hash. If the hash and reference accounting diverge, reset can rebuild an invalid receive ring.
- Several paths use `BUG()` or `BUG_ON()` for invariants such as RX page lookup and descriptor sizing. Violations are catastrophic rather than recoverable.
- Some statistics are derived from small hardware counters that can saturate. `niu_sync_rx_discard_stats()` documents that drops can be lost between read and clear.

## Test and Build Signals

- Static compile signals in this file include:
  - `BUILD_BUG_ON(PAGE_SIZE < 4 * 1024)`.
  - `BUILD_BUG_ON(offsetof(struct page, mapping) != offsetof(union niu_page, next))`.
  - mailbox size checks for `struct rxdma_mailbox` and `struct txdma_mailbox`.
  - wait helper macros reject invalid constant retry/delay arguments.

- Runtime probe/build configuration signals:
  - The PCI path requires a PCIe device with memory resources 0 and 2 and a usable 44-bit or 32-bit DMA mask.
  - The OF/platform path and physical DMA implementation are compiled only under `CONFIG_SPARC64`.
  - MSI-X is opportunistic; failure clears `NIU_FLAGS_MSIX` and falls back to the base IRQ layout.
  - VPD, SPROM, OF properties, PHY probes, LDG mapping validation, DMA ring alignment, and register reset polling all report explicit errors when invariants fail.

- Functional validation signals:
  - `register_netdev()` success indicates discovery and invariant setup passed.
  - `niu_open()` success indicates channel allocation, IRQ registration, NAPI enablement, and full hardware initialization passed.
  - Link readiness is visible through carrier changes driven by `niu_timer()` and ethtool `get_link`.
  - RX/TX data path health is reflected in netdev stats, ethtool stats, TX timeout reset activity, RX/TX channel error logs, and core device error logs.

- No standalone tests are present in this file. The practical validation surface is kernel build coverage for the relevant configuration plus runtime probe/open/traffic/link/ethtool testing on supported NIU hardware or a suitable hardware simulation environment.
