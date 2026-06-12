# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_main.c

## Purpose
This is the main Cisco VIC Ethernet NIC driver implementation. It owns PCI probe/remove, netdev setup, resource allocation, interrupt mode selection, NAPI polling, TX/RX queue lifecycle, link/MTU notifications, reset/hang recovery, RSS/NIC configuration, SR-IOV support, VXLAN offload setup, netdev operations, queue statistics, and module registration.

## Important APIs/data structures
The PCI ID table matches Cisco VIC Ethernet PF, dynamic vNIC, and SR-IOV VF device IDs. Main state is `struct enic` from `enic.h`. The file defines netdev ops for static and dynamic/SR-IOV devices, queue stat ops, NAPI poll functions, interrupt handlers for legacy, MSI, MSI-X I/O, MSI-X error, and MSI-X notify vectors, TX descriptor preparation helpers for VLAN, checksum, TSO, encapsulated packets, queue/resource allocation helpers, reset work, MTU work, and probe/remove.

Important exported or cross-file functions include `enic_is_dynamic`, `enic_sriov_enabled`, `enic_is_valid_vf`, `enic_reset_addr_lists`, `__enic_set_rsskey`, and `enic_ext_cq`.

## Control flow
Probe allocates a multi-queue Ethernet device, enables the PCI device, requests regions, sets DMA mask, maps BARs, registers the vNIC device, initializes device-command support, optionally enables SR-IOV, allocates port profiles, opens and initializes the vNIC, configures ingress VLAN rewrite, initializes hardware resources through `enic_dev_init`, sets real queue counts, initializes timers/work/RFS/locks, sets the MAC address, installs netdev and ethtool ops, configures feature flags including VLAN, checksum, TSO, RSS, RX checksum, VXLAN, high-DMA, and registers the netdev.

Open enables NAPI, requests interrupts, notifies firmware, fills receive queues, enables the device, starts notification/RFS timers, starts queues, and sets carrier based on link notification. Stop reverses the runtime path by stopping queues, timers, interrupts, NAPI, device enablement, notification, and queue buffers. Interrupt handlers schedule NAPI or reset work depending on vector type and error status. NAPI poll functions clean receive and transmit completions and return interrupt credits. TX start selects a work queue, validates descriptor availability, handles VLAN/checksum/TSO/encapsulation variants, maps DMA fragments, writes descriptors, and stops the queue when descriptors run low. Reset work closes and reopens device state under driver locks after queue errors or TX timeout.

## Dependencies
This file depends on Linux PCI, netdevice, VLAN, NAPI, workqueue, interrupt, CPU affinity, RFS, busy-poll, VXLAN, DMA, and module APIs. It includes `cq_enet_desc.h`, vNIC device/interrupt/stats/VIC/resource headers, `enic.h`, `enic_dev.h`, `enic_pp.h`, `enic_clsf.h`, `enic_rq.h`, and `enic_wq.h`. Several helper implementations are in other enic objects listed by the Makefile.

## Integration points
External integration is through `module_pci_driver(enic_driver)`, `struct net_device_ops`, ethtool setup, UDP tunnel offload callbacks, SR-IOV PCI APIs, RFS callbacks, VLAN callbacks, queue stat ops, and firmware/vNIC device commands. Internally it coordinates with `enic_dev.c` for serialized device commands, `enic_ethtool.c` for user controls, `enic_clsf.c` for RFS, and `enic_pp.c` for VF/self port profiles.

## Risks
This file has the broadest blast radius. Interrupt mode selection must keep queue, CQ, NAPI, and vector counts consistent across INTx/MSI/MSI-X. TX DMA mapping failure paths must avoid descriptor leaks and account for queue state correctly. Reset, MTU change, ethtool ring resizing, and API proxy calls share lifecycle state and must coordinate with `enic_api_busy`, RTNL, workqueues, NAPI, and device-command locks. SR-IOV enablement during probe adds cleanup complexity. VXLAN offload depends on firmware patch-level bits and only one configured UDP port. Resource adjustment differs in kdump kernels and when RSS is disabled.

## Test/build signals
Build signals include successful `CONFIG_ENIC` builds with and without `CONFIG_PCI_IOV`, `CONFIG_RFS_ACCEL`, and `CONFIG_NET_POLL_CONTROLLER`. Runtime signals include PCI probe success, BAR mapping, vNIC registration, resource count adjustment, correct queue counts, successful interrupt mode selection, netdev registration, link notifications, RX/TX traffic, ethtool stats, VLAN/RSS/VXLAN feature behavior, SR-IOV VF operations, and clean remove without work/timer/resource leaks.
