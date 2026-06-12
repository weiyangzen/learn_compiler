# Research: sources/linux/drivers/misc/mei/hw-me-regs.h

## Purpose
`hw-me-regs.h` defines PCI device IDs, PCI configuration register offsets, MMIO register offsets, and bit masks for the standard Intel MEI ME hardware backend.

## Important APIs/Data Structures
The file provides many `PCI_DEVICE_ID_INTEL_MEI_*` constants for Intel platform generations, host firmware status register offsets `PCI_CFG_HFS_1` through `PCI_CFG_HFS_6`, MEI MMIO offsets such as `H_CB_WW`, `H_CSR`, `ME_CB_RW`, `ME_CSR_HA`, `H_HPG_CSR`, and `H_D0I3C`, plus host/ME circular-buffer, ready, reset, interrupt, power-gating, D0i3, TRC, and GSC extension-memory bit definitions.

## Control Flow
There is no executable control flow. The constants shape register access in `hw-me.c`, including buffer reads/writes, interrupt enable/clear, reset sequencing, firmware status reads, D0i3 entry/exit, legacy PGI, and GSC/PXP checks.

## Dependencies
It uses common kernel macros such as `BIT()` and is included by `hw-me.c`. It pairs with `hw-me.h`, whose platform configuration enum is selected by PCI driver tables outside this listed subset.

## Integration Points
`hw-me.c` uses `H_CSR` and `ME_CSR_HA` masks to implement `mei_hw_ops`, `PCI_CFG_HFS_*` offsets for sysfs firmware status and SKU quirks, and D0i3/PGI masks for runtime power management. PCI ID constants are expected to be used by MEI PCI device tables.

## Risks
Register masks are hardware contracts; incorrect values can break reset, interrupts, power management, or buffer accounting. The PCI ID list must stay synchronized with platform probe tables. Some comments describe platform generations and quirks; stale comments can hide behavior changes.

## Test/Build Signals
Build failures would appear if constants are renamed without updating `hw-me.c` or PCI tables. Runtime signals include correct interrupt delivery, buffer depth calculation from `H_CBD`, firmware status sysfs output, and stable D0i3/PGI transitions.
