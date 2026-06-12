# Research: sources/linux/drivers/staging/media/atomisp/pci/mmu/sh_mmu_mrfld.c

## Purpose
Provides Merrifield/Silicon Hive ISP3000-specific MMU client callbacks for generic ISP MMU management.

## Important APIs/Data Structures
Defines `MERR_VALID_PTE_MASK`, translation helpers `sh_phys_to_pte()`, `sh_pte_to_phys()`, `sh_get_pd_base()`, TLB flush helper `sh_tlb_flush()`, and global `struct isp_mmu_client sh_mmu_mrfld`.

## Control Flow
Physical addresses are shifted by `ISP_PAGE_OFFSET` to make PTEs, valid bits are masked out when converting back, page-directory base is wrapped through `HOST_ADDRESS()`, and TLB flush invalidates CSS MMU cache.

## Dependencies
Includes CSS type support, generic ISP MMU definitions, Merrifield MMU header, and AtomISP compatibility for `HOST_ADDRESS()`/cache invalidation.

## Integration Points
Passed to `isp_mmu_init()` as the hardware-specific driver.

## Risks
The valid-mask and null-PTE definitions must match hardware. Address shifting assumes page alignment and page size consistent with the generic MMU macros.

## Test/Build Signals
Compile/link validates exported `sh_mmu_mrfld`. Runtime should verify PTE round-trips and TLB invalidation after map/unmap.
