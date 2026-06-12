# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/gaudi.h

## Purpose
This header centralizes high-level platform constants for the Gaudi device: BAR numbering and sizes, fixed physical address windows, engine counts, queue entry sizing, address-space limits, and a few coarse architectural parameters. It acts as a compact topology and memory-layout summary used broadly across the Gaudi driver stack.

## Important APIs/data structures
There are no functions or structs. The important interface is a set of global constants:
- PCI/BAR layout: `SRAM_BAR_ID`, `CFG_BAR_ID`, `HBM_BAR_ID`, `SRAM_BAR_SIZE`, `CFG_BAR_SIZE`.
- Physical windows: `CFG_BASE`, `CFG_SIZE`, `SRAM_BASE_ADDR`, `SRAM_SIZE`, `SPI_FLASH_BASE_ADDR`, `PSOC_SCRATCHPAD_ADDR`, `PCIE_FW_SRAM_ADDR`, `HOST_PHYS_BASE`, `HOST_PHYS_SIZE`.
- Device shape: `GAUDI_MSI_ENTRIES`, `QMAN_PQ_ENTRY_SIZE`, `MAX_ASID`, `MME_NUMBER_OF_MASTER_ENGINES`, `MME_NUMBER_OF_SLAVE_ENGINES`, `TPC_NUMBER_OF_ENGINES`, `DMA_NUMBER_OF_CHANNELS`, `NIC_NUMBER_OF_MACROS`, `NIC_NUMBER_OF_ENGINES`, `NUMBER_OF_IF`, `DEVICE_CACHE_LINE_SIZE`.
- Register-layout helper: `PROT_BITS_OFFS`.

## Control flow
There is no executable flow. These constants feed control flow in other modules:
1. PCI probe and BAR mapping logic uses BAR IDs and sizes.
2. Memory-management and firmware-loading code use fixed base addresses and offsets.
3. Resource enumeration loops use engine-count constants.
4. Interrupt setup uses `GAUDI_MSI_ENTRIES`.
5. Queue-submission code sizes entries using `QMAN_PQ_ENTRY_SIZE`.

## Dependencies
Direct dependencies:
- None beyond the preprocessor.

Implicit dependencies:
- Any Gaudi driver code that assumes these values are authoritative.
- Firmware loaders and memory managers that depend on the fixed SRAM/CFG/HBM and scratchpad layout.

## Integration points
- PCI initialization and BAR mapping.
- Firmware boot and image-placement logic.
- MMU/IOMMU or address-translation setup through `MAX_ASID` and host physical address limits.
- Scheduler/resource-inventory code that instantiates TPC, DMA, MME, NIC, and interface resources.

This file is an anchor for many other Gaudi headers because it defines the architectural scale of the chip.

## Risks
- These values are foundational. Any mismatch with actual silicon or firmware expectations would cascade into broad failures.
- Constants are chip-specific; reusing them for another generation would be incorrect.
- The file encodes assumptions such as only `MAX_ASID == 2`, which may constrain higher-level code.

## Test/build signals
- Strong compile-time utility: includers can use these constants in array sizing and loops.
- No self-validation is present.
- Runtime confidence comes from successful probe, BAR mapping, firmware placement, and resource enumeration across the driver.

