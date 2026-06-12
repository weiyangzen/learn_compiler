# Research: sources/linux/drivers/net/wireless/ath/ath11k/pcic.h

## Purpose
This header declares ath11k PCI-common helper APIs and shared constants for IRQ numbering and PCI register windowing. It is the interface between PCI transport code, MHI setup, HIF operations, CE/DP interrupt handling, and service-to-pipe mapping.

## Important APIs/Data Structures
Important constants are `ATH11K_PCI_IRQ_CE0_OFFSET`, `ATH11K_PCI_IRQ_DP_OFFSET`, `ATH11K_PCI_CE_WAKE_IRQ`, `ATH11K_PCI_WINDOW_ENABLE_BIT`, `ATH11K_PCI_WINDOW_REG_ADDRESS`, `ATH11K_PCI_WINDOW_VALUE_MASK`, `ATH11K_PCI_WINDOW_START`, `ATH11K_PCI_WINDOW_RANGE_MASK`, and `ATH11K_PCI_ACCESS_ALWAYS_OFF`.

The API surface covers MSI assignment and address lookup, register read/write and block read, IRQ config/free/enable/disable, HIF start/stop helpers, CE wake IRQ exception helpers, PCI ops registration, MSI config initialization, and service-to-pipe mapping.

## Control Flow
The header itself has no executable flow. It defines the call sequence used by PCI probe and HIF operations: initialize MSI config, register PCI ops, configure IRQs, start CE/DP interrupt servicing, and stop/free IRQs during teardown.

## Dependencies
It includes `core.h` for `struct ath11k_base`, hardware parameter fields, MSI structures, and CE/DP state declarations. The implementation also expects a registered `struct ath11k_pci_ops` in `ab->pci.ops`.

## Integration Points
`pci.c` is the primary caller. `mhi.c` uses MSI assignment and register helpers. Other ath11k subsystems use the HIF callback table in `pci.c`, which forwards many operations to these declarations.

## Risks
IRQ offsets must match the `irq_name` table and hardware ring-vector conventions. Window constants define how high register offsets are translated through BAR windows; inconsistent use between `pci.c` and `pcic.c` can target the wrong register. Wake IRQ exception helpers assume CE pipe index 2 is the wake IRQ.

## Test/Build Signals
Build catches declaration mismatches with `pcic.c`, `pci.c`, and `mhi.c`. Runtime tests should verify CE/DP IRQ numbering, register window access beyond the first BAR window, MSI user assignment, and wake IRQ exception handling during low-power flows.
