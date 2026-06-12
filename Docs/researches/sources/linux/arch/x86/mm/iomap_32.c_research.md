# Research: sources/linux/arch/x86/mm/iomap_32.c

## Purpose
Provides 32-bit x86 helpers for write-combining I/O mappings and local PFN-based temporary mappings, bridging PAT/memtype policy into the generic iomap interface.

## Important APIs/data structures
- `iomap_create_wc(resource_size_t base, unsigned long size, pgprot_t *prot)`: reserves an MMIO memtype and returns a sanitized WC-compatible `pgprot_t`.
- `iomap_free(resource_size_t base, unsigned long size)`: releases the memtype reservation.
- `__iomap_local_pfn_prot(unsigned long pfn, pgprot_t prot)`: creates a temporary local mapping with cache-mode adjustments.
- Internal guard: `is_io_mapping_possible()`.

## Control flow
`iomap_create_wc()` first rejects address ranges that cannot be represented on non-PAE 32-bit builds, then asks `memtype_reserve_io()` for the actual cache mode. It converts that mode to a kernel PTE protection value and masks unsupported bits with `__default_kernel_pte_mask`.

`__iomap_local_pfn_prot()` adjusts non-WB mappings to UC- when PAT is unavailable, again masks unsupported bits, and delegates the actual mapping to `__kmap_local_pfn_prot()`.

## Dependencies
- PAT/memtype interfaces: `memtype_reserve_io()`, `memtype_free_io()`, `pat_enabled()`, `cachemode2protval()`, `pgprot2cachemode()`.
- 32-bit local kmap machinery via `__kmap_local_pfn_prot()`.
- Kernel PTE-mask globals from x86 MM init.

## Integration points
- Used by iomap consumers that want WC mappings on x86-32.
- Connects generic mapping requests to PAT/MTRR-compatible cache attributes.
- Shares PTE-mask policy with the broader x86 MM initialization code.

## Risks
- Incorrect fallback from WC to UC-/UC on non-PAT hardware would cause silent performance or ordering differences for MMIO.
- The non-PAE addressability check is architecture-specific and easy to overlook if the file is changed for newer physaddr assumptions.

## Test/build signals
- Build sensitivity mainly comes from `CONFIG_X86_PAE` and `CONFIG_PHYS_ADDR_T_64BIT`.
- Runtime validation comes from successful WC mapping creation, correct PAT fallback on older hardware, and absence of memtype reservation conflicts.
