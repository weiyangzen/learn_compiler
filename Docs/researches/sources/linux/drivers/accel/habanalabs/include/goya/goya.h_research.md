# Research: sources/linux/drivers/accel/habanalabs/include/goya/goya.h

## Purpose
- Small hand-written platform constants header for the Goya device family.
- Defines core BAR indices, memory-region bases/sizes, MSI-X capacity, queue entry sizing, and hardware instance counts used across the driver.

## Important APIs/Data Structures
- BAR identifiers: `SRAM_CFG_BAR_ID`, `MSIX_BAR_ID`, `DDR_BAR_ID`.
- BAR and region sizes/bases: `CFG_BAR_SIZE`, `MSIX_BAR_SIZE`, `CFG_BASE`, `CFG_SIZE`, `SRAM_BASE_ADDR`, `SRAM_SIZE`, `DRAM_PHYS_BASE`, `HOST_PHYS_BASE`, `HOST_PHYS_SIZE`.
- Device topology/count constants: `GOYA_MSIX_ENTRIES`, `DMA_MAX_NUM`, `TPC_MAX_NUM`, `MME_MAX_NUM`, `MAX_ASID`.
- Queue-related constant: `QMAN_PQ_ENTRY_SIZE`.
- Miscellaneous offset constant: `PROT_BITS_OFFS`.

## Control Flow
- This header contains no executable control flow.
- Its constants shape higher-level driver control flow by determining how code maps BARs, validates address ranges, sizes queue structures, and iterates over DMA/TPC/MME instances.
- `HOST_PHYS_BASE` and `HOST_PHYS_SIZE` define the host-visible aperture assumptions that other address-programming code must honor.

## Dependencies
- Depends only on normal C preprocessing.
- Many other driver components will depend on these constants, but this header itself does not include other files.
- Several listed register-map headers implicitly rely on these constants for resource sizing or device topology, even when they do not include this file directly.

## Integration Points
- Integrates with PCI BAR mapping, SRAM/CFG window setup, queue-management code, and multi-engine enumeration logic.
- `TPC_MAX_NUM` lines up with the TPC0-TPC7 block naming found in the register-map headers and async-event enum.
- `QMAN_PQ_ENTRY_SIZE` is a direct companion to the `PQ_*` register maps in the various `*_qm_regs.h` files.

## Risks
- These values are architectural assumptions; if they drift from silicon reality, failures propagate broadly across memory mapping and engine enumeration.
- Large host aperture constants mean integer width and overflow handling matter in consumers.
- The header provides raw constants without type wrappers, so callers must avoid implicit truncation or sign issues.
- Because the file is small, it is tempting for code to duplicate values locally, which would create long-lived drift risk.

## Test/Build Signals
- Build-time validation is straightforward: any user of these macros will fail to compile if names change.
- Runtime validation should include BAR mapping sanity checks, queue sizing checks, and iteration across the declared engine counts.
- There are no direct tests in the file; confidence comes from successful device initialization and address programming elsewhere.
