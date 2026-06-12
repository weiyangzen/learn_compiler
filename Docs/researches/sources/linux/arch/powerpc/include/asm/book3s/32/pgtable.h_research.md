# Research: sources/linux/arch/powerpc/include/asm/book3s/32/pgtable.h

## Purpose
Defines the PPC32 Book3S Linux page-table format layered over the classic hash MMU. It maps Linux PTE/PGD semantics onto hash-table backed translations, vmalloc/ioremap layout, and page attribute helpers.

## Important APIs/Data Structures
Important content includes `_PAGE_*` bit definitions, `PAGE_KERNEL*` protections, index/table sizing macros, vmalloc/ioremap layout constants, hash flush helpers like `flush_hash_pages()` and `add_hash_page()`, `pte_update()`, access/dirty/write/young helpers, swap-entry encoding, and caching attribute converters such as `pgprot_noncached()`.

## Control Flow
The documented runtime model is: Linux page tables hold authoritative PTEs, low-level hash fault code installs active mappings into the hardware hash table, and update helpers atomically preserve or clear selected software bits before optionally flushing hash entries. Inline helpers then expose generic MM operations in PPC32-specific form.

## Dependencies
Depends on the generic nopmd page-table model, MMU feature tests, `pgtable-masks.h`, scheduler/task headers, page-table check support, and out-of-line hash management code. Behavior changes with `CONFIG_PTE_64BIT`, KASAN, HIGHMEM, and SMP-related assumptions.

## Integration Points
This is the main architecture page-table contract consumed by generic MM, fault handling, vmalloc/ioremap code, and hash low-level assembly. Many higher-level helpers in Book3S/PPC32 ultimately rest on these definitions.

## Risks
Because hardware and software PTE state are split, update/flush sequencing is subtle: stale `_PAGE_HASHPTE` state or incorrect preservation masks can desynchronize Linux PTEs from hash translations. The large amount of config-specific layout logic also makes address-space regressions possible.

## Test/Build Signals
Build signals are successful compilation under different PTE width, KASAN, and HIGHMEM configs. Runtime signals include correct faults, mprotect/writeback behavior, vmalloc/ioremap operation, and stable hash-table TLB synchronization.
