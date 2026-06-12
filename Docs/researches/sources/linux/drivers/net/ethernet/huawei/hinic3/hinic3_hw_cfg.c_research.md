# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_hw_cfg.c

## Purpose
Initializes configuration-management state, MSI-X allocation bookkeeping, and firmware-reported device capabilities. It exposes helpers for allocating/freeing IRQ vectors and querying NIC resource limits and physical port IDs.

## Important APIs/Data Structures
Exports `hinic3_init_cfg_mgmt()`, `hinic3_free_cfg_mgmt()`, `hinic3_alloc_irqs()`, `hinic3_free_irq()`, `hinic3_init_capability()`, `hinic3_support_nic()`, `hinic3_func_max_qnum()`, and `hinic3_physical_port_id()`. It fills `struct hinic3_cfg_mgmt_info`, `struct hinic3_irq_info`, and `struct hinic3_dev_cap`.

## Control Flow
Initialization allocates `cfg_mgmt`, computes the needed interrupt count from HWIF attributes, allocates IRQ bookkeeping, calls `pci_alloc_irq_vectors()`, and records each vector/entry pair. Capability initialization sends `CFG_CMD_GET_DEV_CAP` to firmware, parses public resources, and if NIC is supported parses max SQ/RQ/default queue counts. IRQ allocation scans the bitmap-like array under `irq_mutex`, marks entries allocated, and returns `msix_entry` records.

## Dependencies
Depends on PCI MSI-X allocation, firmware command structures in `hinic3_hw_intf.h`, mailbox send support, `hinic3_hwif` function attributes, and service type definitions from `hinic3_hwdev.h`.

## Integration Points
`hinic3_hwdev.c` calls this before communication channel setup consumes IRQs for AEQ/CEQ. `hinic3_lld.c` later attaches auxiliary services only when `hinic3_support_nic()` is true. NIC probe uses `hinic3_func_max_qnum()` to size `alloc_etherdev_mq()`.

## Risks
`hinic3_init_irq_info()` allocates the IRQ array using the raw hardware interrupt count but records `num_irq_hw` as the clamped needed count; allocation users rely on `num_irq` after `pci_alloc_irq_vectors()`. A zero-vector result is fatal. Capability parsing depends on `supp_svcs_bitmap` before NIC-specific capability parsing.

## Test/Build Signals
Probe logs should show successful MSI-X allocation and capability parsing. Runtime tests should cover low-vector systems where requested queues are reduced. Build checks validate mailbox command structure sizes and PCI IRQ APIs.
