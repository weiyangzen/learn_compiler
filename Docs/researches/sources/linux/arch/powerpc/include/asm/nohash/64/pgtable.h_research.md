# Research: sources/linux/arch/powerpc/include/asm/nohash/64/pgtable.h

## Purpose
Defines the 64-bit nohash virtual layout, PMD/PUD/P4D helpers, swap encoding, and vmemmap/exception patch interfaces for Book3E-style nohash paging.

## Important APIs/data structures
- Address-space macros define `KERN_VIRT_*`, `VMALLOC_*`, `KERN_IO_*`, `IOREMAP_*`, `FIXADDR_*`, and `VMEMMAP_*`.
- `pmd_set()`, `pmd_clear()`, `pmd_pte()`, `pud_set()`, `pud_clear()`, `pud_pgtable()`, `pud_pte()`, `pte_pud()`, and `p4d_set()` expose table manipulation.
- `huge_ptep_set_wrprotect()` and `ptep_clear_flush_young()` specialize huge-page and accessed-bit handling.
- Swap helpers define `SWP_TYPE_BITS`, `__swp_*`, and `_PAGE_SWP_EXCLUSIVE`.
- `vmemmap_create_mapping()`, `vmemmap_remove_mapping()`, and `patch_exception()` connect paging state to early exception and memory-model setup.

## Control flow
Runtime code allocates and links PMD/PUD/P4D objects, mutates huge PTEs through `pte_update()`, interprets swap entries with the local encoding, and uses the virtual-layout constants when building vmalloc, ioremap, and vmemmap regions.

## Dependencies
Includes `linux/sizes.h`, `asm/nohash/64/pgtable-4k.h`, barriers, asm constants, and `asm/nohash/pte-e500.h`.

## Integration points
This is the core nohash PPC64 pgtable layer included by `asm/nohash/pgtable.h`. It feeds generic mm walks, huge-page operations, memory hotplug/vmemmap work, and exception patching.

## Risks
The file mixes layout policy, swap ABI, and exception patch hooks. Errors here can corrupt virtual-region boundaries or cause huge-page/write-protect logic to diverge from the actual PTE format.

## Test/build signals
Signals include PPC64 nohash builds, huge-page write-protect and young-bit paths, swap encode/decode correctness, and vmemmap population/removal coverage.
