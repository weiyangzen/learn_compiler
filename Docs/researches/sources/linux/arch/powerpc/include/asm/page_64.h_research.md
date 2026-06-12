# Research: sources/linux/arch/powerpc/include/asm/page_64.h

## Purpose
Provides PPC64-specific hardware-page constants, segment-id helpers, page-clearing primitives, and default VMA flag policies.

## Important APIs/data structures
- `HW_PAGE_SHIFT`, `HW_PAGE_SIZE`, `HW_PAGE_MASK`, and `PAGE_FACTOR` separate Linux page size from the firmware/IOMMU 4K hardware page granule.
- `SID_SHIFT`, `SID_MASK`, `ESID_MASK`, `GET_ESID()`, and the 1T variants define segment-id extraction.
- `pte_basic_t`, `clear_page()`, `copy_page()`, and `ppc64_pft_size` supply low-level page operations and table-size metadata.
- `VMA_DATA_DEFAULT_FLAGS` and `VMA_STACK_DEFAULT_FLAGS*` encode 32-bit vs 64-bit task execution policies.

## Control flow
Runtime `clear_page()` batches eight `dcbz` operations per loop iteration using cache geometry from `ppc64_caches`. Policy macros choose stack/data execute permissions based on `is_32bit_task()`.

## Dependencies
Depends on asm constants, cache metadata, and generic getorder support.

## Integration points
Included by `asm/page.h`; its constants are consumed by PPC64 MMU, ELF/VMA setup, and page operation code.

## Risks
The distinction between Linux page size and hardware 4K granules is central for firmware-facing interfaces. Mistakes here can break TCE/IOMMU assumptions or segment calculations.

## Test/build signals
Signals include PPC64 builds with both 4K and 64K Linux pages, plus runtime use of `clear_page()` and correct 32-bit-task stack/data policies.
