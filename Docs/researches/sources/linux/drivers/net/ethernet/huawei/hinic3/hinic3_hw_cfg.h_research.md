# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_hw_cfg.h

## Purpose
Declares configuration-management structures and APIs for IRQ tracking and device capability data. It gives the rest of the driver a stable way to allocate MSI-X vectors and inspect firmware resource limits.

## Important APIs/Data Structures
`struct hinic3_irq` records an IRQ vector, MSI-X table entry, and allocation state. `struct hinic3_irq_info` owns the IRQ array, hardware/actual counts, and a mutex. `struct hinic3_nic_service_cap` and `struct hinic3_dev_cap` hold NIC queue limits, supported services, COS masks, port ID, and max VF count. Public helpers initialize/free config management, allocate/free IRQs, initialize capability, and query NIC support, max queue count, and physical port.

## Control Flow
Consumers call `hinic3_init_cfg_mgmt()` early in hardware-device setup, then `hinic3_init_capability()` after management channels exist. Later subsystems request vectors through `hinic3_alloc_irqs()` and return them with `hinic3_free_irq()`.

## Dependencies
Depends on Linux mutex and PCI definitions and forward-declares `struct hinic3_hwdev`. Runtime definitions depend on firmware capability commands and hardware interface attributes.

## Integration Points
Used by `hinic3_hwdev.c` for AEQ/CEQ interrupt assignment, `hinic3_netdev_ops.c` for queue-pair IRQ changes, and `hinic3_main.c` for NIC queue sizing through service capabilities.

## Risks
The IRQ allocator is simple first-fit state in memory; missed frees reduce available vectors until device teardown. Capability values are trusted by queue allocation and netdev sizing, so malformed firmware data can affect resource allocation.

## Test/Build Signals
Compile-time consumers should include this header for IRQ and capability types. Runtime signals include successful `pci_alloc_irq_vectors()` and queue count adjustment warnings when hardware resources are limited.
