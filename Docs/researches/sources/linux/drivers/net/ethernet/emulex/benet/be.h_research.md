# Research: sources/linux/drivers/net/ethernet/emulex/benet/be.h

## Purpose

`be.h` is the central shared header for the Emulex/ServerEngines `be2net` driver. It defines driver identity, supported PCI device IDs, hardware limits, queue abstractions, TX/RX objects, statistics, adapter-wide state, feature flags, chip predicates, queue iteration helpers, bitfield access helpers, protocol helpers, error handling helpers, and function prototypes used across the be2net implementation objects.

## Important APIs/data structures

- Driver constants identify `DRV_NAME`, descriptions, vendor IDs, BE2/BE3/OneConnect/Lancer/Skyhawk device IDs, MTU/GSO limits, queue lengths, RSS/hash sizes, VF limits, MSI-X limits, and firmware string sizes.
- `struct be_dma_mem` and `struct be_queue_info` describe coherent DMA-backed rings, with inline helpers for power-of-two index wrapping and queue head/tail access.
- `struct be_eq_obj`, `be_mcc_obj`, `be_tx_obj`, and `be_rx_obj` model event queues, firmware command queues, TX queues/completion queues, and RX queues/completion queues.
- `struct be_tx_stats`, `be_rx_stats`, and `be_drv_stats` collect per-queue and adapter-level counters, with `u64_stats_sync` for 64-bit stats synchronization.
- `struct be_adapter` is the main driver state object, holding PCI/netdev references, BAR mappings, mailbox/MCC state, interrupt vectors, TX/RX queues, work items, filtering lists, VLANs, resources, SR-IOV state, RoCE state, flow control, firmware versions, hwmon data, RSS data, BMC filters, error recovery, and device identity.
- Chip predicates such as `lancer_chip()`, `skyhawk_chip()`, `BE3_chip()`, and `BE2_chip()` are controlled by `CONFIG_BE2NET_*` symbols.
- AMAP and WRB helper macros manipulate packed hardware bitfields for completions and TX work request blocks.

## Control flow

This header primarily provides inline helper flow rather than top-level execution. Queue helpers advance ring indices and compute entry addresses. Interrupt sizing helpers derive maximum RX/TX/combined IRQ needs from adapter resources and online CPUs. Chip predicate macros gate runtime branches in implementation files based on both compile-time chipset support and PCI device ID. Error helpers set, clear, and test adapter error flags while forcing carrier down when entering error states. Protocol helpers classify skb payloads as IPv4, TCP, UDP, IPv6 extension-header cases for TX offload decisions.

## Dependencies

The header includes Linux PCI, netdevice/etherdevice, TCP/IP/IPv6, VLAN, workqueue, interrupt, firmware, allocation, `u64_stats_sync`, cpumask, and hwmon APIs. It depends on sibling headers `be_hw.h` and `be_roce.h` for hardware command structures, constants such as `QNQ_MODE` and `RDMA_ENABLED`, and RoCE declarations. It depends on Kconfig symbols from `benet/Kconfig` for chip-family predicate compilation.

## Integration points

Implementation files listed in the local Makefile use this header to share a single adapter model across core netdev setup, firmware commands, ethtool, and RoCE support. The netdev stack is represented through `struct net_device`, NAPI, skb protocol helpers, VLAN data, carrier state, and ethtool ops declaration. PCI/MSI-X integration is represented through `struct pci_dev`, BAR pointers, `msix_entry`, and IRQ sizing helpers. HWMON integration is represented through `struct be_hwmon`, and SR-IOV integration through VF resource/configuration fields.

## Risks

`struct be_adapter` is broad and shared across many subsystems, so changes can have large blast radius. Queue length and wrap helpers assume power-of-two lengths and call `BUG_ON()` otherwise. Conditional chip predicates can compile entire hardware paths out, so build coverage must include different `CONFIG_BE2NET_*` combinations. AMAP bitfield helpers depend on structure layout and bit-size assumptions; incorrect field definitions can silently corrupt hardware work requests or completions. Error helpers change carrier state and log link down, so callers must avoid repeated noisy transitions. Several helpers inspect IP headers and assume skb header pointers are valid for the selected offload path.

## Test/build signals

Build signals include successful compilation of `be_main.o`, `be_cmds.o`, `be_ethtool.o`, and `be_roce.o` with all chipset selectors enabled and with individual selectors disabled. Static validation should watch for power-of-two queue lengths, missing fields referenced by AMAP macros, and Kconfig/HWMON combinations. Runtime signals include successful adapter probe, queue creation/destruction, MSI-X/NAPI operation, TX/RX traffic with checksum/LSO/VLAN/VXLAN paths, ethtool stats and settings, SR-IOV VF setup, firmware error recovery, hwmon temperature exposure when configured, and RoCE add/remove/shutdown coordination on supported Skyhawk hardware.
