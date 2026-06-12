# Research: sources/linux/drivers/scsi/hisi_sas/hisi_sas.h

## Purpose
This header is the shared contract for the HiSilicon SAS driver. It defines host, PHY, port, device, queue, slot, hardware-operation, debugfs, and DMA table structures used by the common core and hardware-specific implementations.

## Important APIs/Data Structures
Core limits include maximum PHYs, queues, queue slots, devices, and command tags. `struct hisi_sas_phy`, `hisi_sas_port`, `hisi_sas_cq`, `hisi_sas_dq`, `hisi_sas_device`, and `hisi_sas_slot` model libsas-facing topology and hardware queue state. `struct hisi_sas_hw` is the low-level operation table for hardware versions. `struct hisi_hba` is the central host adapter state containing platform/PCI device pointers, registers, SAS address, queue arrays, device table, DMA memory, flags, workqueue, debugfs storage, and hardware callbacks. DMA ABI structures include command headers, ITCT/IOST tables, initial FIS, breakpoints, SGEs, SMP/STP/SSP command tables, status buffers, and per-slot buffer tables.

## Control Flow
Hardware-specific files fill `hisi_sas_hw`; the common probe path allocates `hisi_hba`, initializes PHY/queue/device arrays, allocates DMA memory described here, registers with libsas, and calls hardware callbacks. Task execution allocates a slot, prepares protocol-specific command tables, and delivers through DQ/CQ structures.

## Dependencies
The header depends on Linux ACPI, PCI, platform, PM, regmap, debugfs, DMA, libata, libsas, and SCSI transport types.

## Integration Points
`hisi_sas_main.c` implements the exported common APIs declared here. Hardware version files consume the structures and callbacks to program registers and descriptors. The SCSI/libras transport uses `hisi_sas_stt` and libsas callbacks.

## Risks
Many structures are hardware DMA ABI and alignment-sensitive; reordering fields, especially after the warning in `struct hisi_sas_slot`, can break descriptor addressing. Queue and device limits drive memory size and tag allocation. Debugfs arrays scale with `HISI_SAS_MAX_DEBUGFS_DUMP` and can be memory-heavy.

## Test/Build Signals
Build coverage spans all HiSilicon SAS hardware versions. Runtime signals include successful DMA allocation, correct queue/slot indexing, libsas discovery, reset recovery, and hardware-version callback compatibility.
