# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_main.c

## Purpose
This is the PVRDMA driver's PCI, module, interrupt, netdevice, GID, and RDMA-device registration core. It probes VMware PVRDMA PCI devices, initializes shared rings and capabilities, binds to the paired VMXNET3 netdevice, registers RDMA verbs, handles interrupts, and tears everything down.

## Important APIs/Data Structures
Key data includes global `pvrdma_device_list`, `event_wq`, `pvrdma_dev_ops`, optional SRQ ops, PCI ID table, and `pci_driver`. Important functions include `pvrdma_pci_probe()`, `pvrdma_pci_remove()`, `pvrdma_register_device()`, interrupt handlers for response/async/CQ vectors, GID add/delete helpers, netdevice notifier work, module init/exit, and event dispatch helpers.

## Control Flow
Probe allocates `pvrdma_dev`, enables PCI, maps registers and driver UAR, allocates the shared region and command/response slots, creates async/CQ notification page directories, publishes the shared-region DMA address, validates capabilities, locates paired VMXNET3, allocates interrupts and UAR/GID tables, activates the device, registers the IB device, and installs a netdevice notifier. Interrupt vector 0 completes command responses, vector 1 dispatches async QP/CQ/SRQ/port events, and later vectors dispatch CQ completion callbacks. Remove unregisters notifiers and IB device, disables interrupts, resets the device, frees DMA/MMIO resources, tables, and PCI state.

## Dependencies
It depends on PCI, DMA coherent memory, RDMA core registration, VMXNET3 pairing, netdevice notifier APIs, page-directory helpers, command ABI, and all verb implementations.

## Integration Points
This file connects the PVRDMA hardware function to RDMA core via `ib_device_ops`, to Ethernet via `ib_device_set_netdev()`, to GID cache callbacks, and to object tables used by CQ/QP/SRQ files.

## Risks
Probe has a long unwind chain with many hardware resources. Device support depends on RoCE version/capability checks and same-slot VMXNET3 assumptions. Event handlers use handle modulo indexing and refcounts to race with destroy paths.

## Test/Build Signals
Signals include module load registering a PCI driver, probe logs showing device/driver versions and paired netdev, successful `ib_register_device()`, interrupts firing for commands/events/CQs, and remove completing without leaks or dangling netdevice references.
