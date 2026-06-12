# Research: sources/linux/arch/powerpc/mm/book3s64/hash_pgtable.c

## Purpose
Holds hash-MMU-specific page-table helpers outside the main fault path. The file covers vmemmap bolting, kernel-page mapping, hash THP bookkeeping, collapse or split synchronization, transparent-hugepage capability checks, and strict kernel permission changes for bolted mappings.

## Important APIs/Data Structures
- `hash__vmemmap_create_mapping()` and `hash__vmemmap_remove_mapping()`: sparse-vmemmap helpers that bolt or remove hash mappings.
- `hash__map_kernel_page()`: used for kernel or ioremap-style mappings.
- `hash__pmd_hugepage_update()`, `hash__pmdp_collapse_flush()`, `hash__pmdp_huge_get_and_clear()`: PMD-level THP update and teardown helpers.
- `hash__pgtable_trans_huge_deposit()` and `hash__pgtable_trans_huge_withdraw()`: manage the deposited PTE fragment that stores per-subpage HPTE metadata.
- `hash__mark_rodata_ro()` and `hash__mark_initmem_nx()`: strict-RWX permission changers for the bolted linear map.

## Control Flow
Boot and hotplug paths call the vmemmap and section-mapping helpers to create or remove bolted mappings through `htab_bolt_mapping()` and `htab_remove_mapping()`. THP operations use the PMD update helpers to atomically change huge PMDs and, if hash entries exist, flush them through `hpte_do_hugepage_flush()`. Collapse handling is more conservative: it clears the PMD, sends IPIs to serialize against lockless PTE lookups, then flushes the covered hash-table range before higher-level collapse continues. For strict kernel permissions, `hash__change_memory_range()` either performs direct bolted-HPTE permission updates or coordinates a real-mode stop-machine sequence under LPAR so all CPUs observe the change safely.

## Dependencies
- Uses `flush_hash_hugepage()` and `mmu_hash_ops.hpte_updateboltedpp()` from the broader hash subsystem.
- Cooperates with `hash_hugepage.c`, which expects deposited slot-array storage to exist at a fixed PMD-relative location.
- Depends on `pgtable.c` for generic THP hooks and on firmware feature checks to choose safe permission-change sequencing.

## Integration Points
- Exported `hash__has_transparent_hugepage()` feeds higher-level feature detection.
- `pgtable.c` delegates hash THP deposit or withdraw hooks and strict-RWX transitions to this file when radix is not enabled.
- Memory-hotplug and sparsemem code use the create or remove mapping entry points to manage kernel metadata ranges.

## Risks
- The deposited-table convention is a hidden ABI between multiple files; changing the PMD-relative storage layout would break flush and fault paths.
- `serialize_against_pte_lookup()` exists because lockless page-table walkers can otherwise race with PMD format changes; omitting that barrier would cause type confusion.
- Real-mode permission changes under LPAR are operationally delicate and depend on stop-machine coordination plus exact barrier ordering.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL(hash__has_transparent_hugepage)` marks one externally consumed capability signal.
- Tracepoints for hugepage PMD updates provide runtime visibility when THP state changes.
- Build-time feature guards such as `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_TRANSPARENT_HUGEPAGE`, and `CONFIG_STRICT_KERNEL_RWX` heavily change the active surface area.
