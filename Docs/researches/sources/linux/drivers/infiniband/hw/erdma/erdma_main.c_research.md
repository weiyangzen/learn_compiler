# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_main.c

## Purpose
This file is the ERDMA PCI/module entry point and RDMA device registration layer. It handles PCI probe/remove, BAR mapping, DMA pool setup, hardware init/reset, MSI-X allocation, common IRQ setup, AEQ/CMDQ/CEQ initialization, device capability query/configuration, resource bitmap setup, netdev binding by MAC address, protocol-specific operation registration, and module init/exit.

## Important APIs/Data Structures
- `erdma_pci_driver` binds Alibaba PCI device `0x107f`.
- `erdma_device_ops` contains common RDMA verbs, while `erdma_device_ops_iwarp` and `erdma_device_ops_rocev2` add protocol-specific CM or AH/GID behavior.
- `erdma_netdev_event()` tracks MTU changes on the paired netdev.
- `erdma_dev_attrs_init()` fills firmware limits and capability flags through command queue queries.
- `erdma_res_cb_init()` initializes bitmap allocators for PD, STAG index, and AH resources.

## Control Flow
Module init first creates the CM workqueue with `erdma_cm_init()`, then registers the PCI driver. PCI probe calls `erdma_probe_dev()` to enable PCI, allocate `struct erdma_dev`, request and map BARs, reject nonfunctional functions, create response and doorbell DMA pools, set the DMA mask, allocate MSI-X vectors, request the common IRQ, initialize AEQ and command queue, wait for hardware init completion, create CEQs, and arm command queue completion handling. It then calls `erdma_ib_device_add()` to query attributes, configure extended doorbells if supported, install protocol-specific and common RDMA ops, initialize xarrays/resource bitmaps/refcounts, read peer MAC, create the reflush workqueue, bind to the matching netdev, register the `ib_device`, and install a netdev notifier.

Remove unregisters the notifier and IB device, destroys workqueue and resource controls, uninitializes CEQs, resets hardware, destroys command/async queues, frees IRQs/vectors, destroys DMA pools, unmaps BARs, releases regions, deallocates the IB device, and disables PCI.

## Dependencies
- Depends on Linux PCI, MSI-X, DMA pools, netdevice notifiers, IPv6 EUI-48 helper, workqueues, xarrays, and RDMA core APIs.
- Depends on `erdma.h`, `erdma_cm.h`, and ERDMA verbs declarations.
- Uses command queue, EQ, and CM APIs implemented in other listed ERDMA files.

## Integration Points
- Supplies `ib_device_ops` consumed by RDMA core and protocol-specific CM/AH/GID behavior.
- Pairs each RDMA device with a netdev by comparing BAR-reported MAC against `netdev->perm_addr`.
- Common IRQ calls both command queue completion and AEQ event handlers.
- Device attributes initialized here drive validation and limits in verbs/QP/CQ/MR paths.

## Risks
- The BAR request check requires selected memory BARs to equal `ERDMA_BAR_MASK`; platform BAR layout changes can reject otherwise usable devices.
- Probe and unwind ordering is tightly coupled: CEQs require command queue, command queue requires AEQ/common IRQ/DMA pools, and IB registration requires device attributes.
- Netdev lookup returns `-EPROBE_DEFER` until the matching netdev appears, so probe timing depends on network device registration.
- Protocol selection changes registered operation sets, so mixed iWARP/RoCEv2 behavior must be tested separately.

## Test/Build Signals
- Build signal includes successful linking with CM, command queue, CQ, EQ, QP, and verbs objects.
- Runtime signals include successful PCI probe, hardware init-done polling, command queue queries, CEQ creation, netdev binding, `ib_register_device()`, MTU-change handling, and clean remove.
