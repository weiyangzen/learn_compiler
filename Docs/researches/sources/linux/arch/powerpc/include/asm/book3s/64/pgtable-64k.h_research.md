# Research: sources/linux/arch/powerpc/include/asm/book3s/64/pgtable-64k.h

## Purpose
Holds small 64K-page PPC64 pgtable specializations that do not fit the common pgtable header. In this subset it mainly provides the hash-only 4K-PFN remap entry point.

## Important APIs/Data Structures
The only visible API here is `remap_4k_pfn(struct vm_area_struct *, unsigned long, unsigned long, pgprot_t)`, which calls `hash__remap_4k_pfn()` and explicitly `BUG()`s if radix mode is active.

## Control Flow
Runtime flow is straightforward: the helper is called from mapping code on a 64K-base-page kernel, checks translation mode, and forwards to the hash implementation for sub-64K remaps.

## Dependencies
Depends on the common pgtable/radix/hash infrastructure and on 64K-page kernels. The stubbed `CONFIG_HUGETLB_PAGE` block signals that hugetlb-specific material may live here in other revisions even though this subset contains none.

## Integration Points
Integrated into the main PPC64 pgtable layer, which conditionally includes this header under `CONFIG_PPC_64K_PAGES`. It services callers that need 4K PFN mappings on a 64K hash kernel.

## Risks
The explicit `BUG()` means any wrong-mode caller will crash rather than fail gracefully. Because the header is sparse, future additions can easily hide mode assumptions unless they stay consistent with the surrounding pgtable logic.

## Test/Build Signals
Build signal is successful inclusion on 64K-page kernels. Runtime signal is successful 4K PFN remap behavior on hash-mode systems and an intentional hard failure if code reaches this helper under radix unexpectedly.
