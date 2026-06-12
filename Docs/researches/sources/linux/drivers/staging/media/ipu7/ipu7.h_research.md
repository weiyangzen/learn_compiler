# Research: sources/linux/drivers/staging/media/ipu7/ipu7.h

## Purpose
This header defines the core Intel IPU7 driver contract shared by the PCI root driver and IPU subsystem drivers. It names firmware files and PCI IDs, models the root `ipu7_device`, declares platform-data structures for ISYS/PSYS and MMU hardware variants, and exposes a small set of cross-file helper APIs.

## Important APIs/Data Structures
- `enum ipu_version` plus `is_ipu7()`, `is_ipu7p5()`, and `is_ipu8()` classify supported hardware generations.
- `struct ipu7_device` stores the PCI device, auxiliary children, buttress state, firmware pointer/name, optional non-secure firmware code region, BAR mappings, hardware version, secure-mode state, and probe-readiness flag.
- MMU constants define address widths, max MMU counts, TLB stream counts, ZLX/UAO capacities, L1/L2 block sizing, and firmware code-region address windows.
- `struct ipu7_mmu_hw`, `struct ipu7_mmu_pdata`, `struct ipu7_hw_variants`, `struct ipu_isys_internal_pdata`, and `struct ipu_psys_internal_pdata` describe per-generation hardware layout.
- Export declarations include `request_cpd_fw()`, `ipu_internal_pdata_init()`, and `ipu7_dump_fw_error_log()`.

## Control Flow
The header does not implement control flow beyond inline hardware-version predicates. Its structs are populated by platform-data tables, passed into ISYS/PSYS auxiliary devices, consumed by MMU initialization, and used by PM/firmware/buttress code to coordinate the device lifecycle.

## Dependencies
It includes Linux list, PCI, and types headers and the local buttress header. Consumers must also provide definitions for `struct ipu7_bus_device`, `struct pci_dev`, and `struct firmware` through forward declarations or included headers.

## Integration Points
`ipu7_device` is the central object placed in PCI driver data and referenced by child bus devices. The MMU and subsystem pdata structures align the root probe with MMU setup, DMA code, ISYS/PSYS subsystem drivers, and firmware boot paths. Firmware names and PCI IDs must match Kconfig/module tables and installed firmware layout.

## Risks
Many array bounds are fixed by macros such as `IPU_MMU_MAX_NUM`, `IPU_MMU_MAX_TLB_L1_STREAMS`, `IPU_ZLX_MAX_NUM`, and `IPU_UAO_PLANE_MAX_NUM`; platform-data initializers must not exceed them. The non-secure firmware address window is limited to 31-bit MMU accessibility, so mismatched firmware placement can fail at runtime. The header has shared ABI impact: changing struct shape or constants affects several local drivers.

## Test/Build Signals
Compile signals include successful inclusion by IPU7 PCI, MMU, bus, buttress, firmware, and ISYS/PSYS files without incomplete-type misuse. Runtime signals are indirect: correct firmware file selection, correct MMU stream setup, and working subsystem auxiliary devices indicate these declarations match the implementation.
