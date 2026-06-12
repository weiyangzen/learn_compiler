# Research: sources/linux/arch/powerpc/include/asm/pgtable.h

## Purpose
Provides the top-level PowerPC pgtable interface above Book3S/nohash differences, exposing common PFN/prot accessors, MMU cache-update hooks, fragment helpers, and memory-hotplug support predicates.

## Important APIs/data structures
- Includes either `asm/book3s/pgtable.h` or `asm/nohash/pgtable.h`.
- `set_ptes()`, `set_pte_at_unchecked()`, and `update_mmu_cache_range()` are the key installation/cache hooks.
- Accessors `pte_pfn()`, `pte_pgprot()`, `pmd_pgprot()`, `pud_pgprot()`, `pgprot_nx()`, `pmd_page_vaddr()`, and `pmd_pgtable()` expose shared entry semantics.
- `pte_frag_get()` and `pte_frag_set()` abstract optional PTE fragment state in `mm_context_t`.
- `arch_supports_memmap_on_memory()` gates PPC64 radix memmap-on-memory support.

## Control flow
New mappings are installed with `set_ptes()`/`set_pte_at_unchecked()`, then optionally passed to `__update_mmu_cache()` when the platform needs eager cache or hash-table synchronization. Fragment helpers become no-ops unless the sub-architecture defines `PTE_FRAG_NR`.

## Dependencies
Depends on mmdebug/mmzone, processor/MMU/page/tlbflush headers, and the selected sub-architecture pgtable backend.

## Integration points
This is the arch-visible interface used by generic mm code, mapping installation, page-fault completion, and PPC64 memory-hotplug support.

## Risks
It sits on the boundary between generic MM and architecture backends. Incorrect assumptions about eager MMU cache updates or fragment presence can cause subtle performance or correctness issues.

## Test/build signals
Signals include Book3S and nohash builds, page-fault completion paths, and PPC64 memmap-on-memory coverage where radix is enabled.
