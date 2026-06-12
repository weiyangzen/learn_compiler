# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/gaudi2.h

## Purpose
This hand-written header provides core Gaudi2 platform constants: BAR identifiers and sizes, physical and virtual base addresses, reserved VA ranges, MSI-X sizing, queue entry sizes, ARC/DCCM counts, and topology counts for major engine classes. It is a compact architectural summary used by the rest of the driver stack.

## Important APIs/data structures
The interface is entirely macro-based. Important categories are:
- PCIe/BAR layout: `SRAM_CFG_BAR_ID`, `MSIX_BAR_ID`, `DRAM_BAR_ID`, `CFG_BAR_SIZE`, `MSIX_BAR_SIZE`.
- Physical address map: `CFG_BASE`, `CFG_SIZE`, `CFG_REGION_SIZE`, flash and SRAM ranges, `DRAM_PHYS_BASE`, host physical windows.
- Reserved virtual ranges: ARC-on-HBM, ARC-on-host, hugepage host range, and virtual MSI-X doorbell range.
- Interrupt and queue sizing: `RESERVED_MSIX_UNEXPECTED_USER_ERROR_INTERRUPT`, `GAUDI2_MSIX_ENTRIES`, `QMAN_PQ_ENTRY_SIZE`.
- Architectural counts: `MAX_ASID`, `NUM_ARC_CPUS`, `ARC_DCCM_BLOCK_SIZE`, dcore count, per-engine counts for TPC, MME, HIF, PDMA, ROT, HMMU, VDEC, XBAR, NIC, and queue-manager related objects.
- Misc hardware characteristics: `TPC_NUM_OF_KERNEL_TENSORS`, `MME_NUM_OF_LFSR_SEEDS`, `DEVICE_CACHE_LINE_SIZE`.

## Control flow
There is no control flow in the file. Its constants are consumed by many higher-level flows:
1. PCIe probe and BAR mapping use the BAR IDs and sizes.
2. MMU/VA management uses the physical bases, host ranges, and reserved VA windows.
3. Driver data-structure sizing and loops use the engine-count macros.
4. Queue-manager setup uses counts such as `NUM_OF_PQ_PER_QMAN`, `NUM_OF_CQ_PER_QMAN`, and `NUM_OF_CP_PER_QMAN`.

## Dependencies
- This header is foundational for other listed files, especially `rot0_qm_regs.h` and `gaudi2_async_events.h`, because their repeated register and event families match the counts defined here.
- Depends only on basic preprocessing; it does not include other headers.

## Integration points
- Device initialization code uses it to map BARs and carve reserved memory/VA regions.
- Engine enumeration logic uses the count macros to build per-dcore and per-engine software tables.
- Queue-manager, ARC, NIC, and interrupt-management code all derive structural expectations from this file.

## Risks
- Many values are architectural constants with global effect; stale or mismatched values would corrupt address mapping or array sizing across the driver.
- Several counts are subtly non-uniform, such as `NUM_DCORE0_TPC` being different from the generic `NUM_OF_TPC_PER_DCORE`, so code that assumes uniformity can break.
- Reserved VA ranges are precise and non-overlapping by convention; misuse can cause hard-to-debug MMU issues.

## Test/build signals
- Build signal: this header is a central source of compile-time constants and should be included widely without requiring companion definitions.
- Runtime signal: correct BAR mapping, engine enumeration, and memory-range handling all depend on these constants being accurate.
