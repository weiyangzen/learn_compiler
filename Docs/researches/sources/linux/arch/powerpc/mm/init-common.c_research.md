# Research: sources/linux/arch/powerpc/mm/init-common.c

## Purpose
Holds PowerPC MM initialization shared across 32-bit and 64-bit variants, especially early KUEP/KUAP setup and page-table slab-cache initialization for higher-level page tables.

## Important APIs and Data Structures
- Policy/setup entry points are `setup_kup()`, weak `setup_kuep()`, `pgtable_cache_add()`, and `pgtable_cache_init()`.
- Global state includes `memstart_addr`, `kernstart_addr`, `kernstart_virt_addr`, enable flags `disable_kuep` / `disable_kuap`, and `pgtable_cache[]`.
- The file uses a family of generated constructor helpers `ctor_*()` to zero tables in kmem caches sized by page-table index order.

## Control Flow
Early-param handlers `parse_nosmep` and `parse_nosmap` toggle KUEP/KUAP policy before full MMU setup. Later, `setup_kup()` delegates to `setup_kuap()` and `setup_kuep()`, while page-table initialization builds kmem caches on demand for PGD/PMD/PUD table orders, ensuring alignment is sufficient for RCU batch-free metadata encoding.

## Dependencies
Depends on page-table type definitions, KUP/KUEP hooks, SMP CPU identification, slab cache APIs, and architecture constants like `MAX_PGTABLE_INDEX_SIZE`. It also exports common global addresses to the rest of the PowerPC memory subsystem.

## Integration Points
`MMU_init()` paths in `init_32.c` and `init_64.c` consume the globals and `setup_kup()` policy, while page-table allocation code and KVM HV reuse `pgtable_cache[]` and exported `pgtable_cache_add()`. The weak `setup_kuep()` lets subarchitectures provide a stronger implementation.

## Risks
Incorrect early-policy parsing can silently disable security features. Page-table cache alignment is also a correctness issue because low bits are reused for RCU batch metadata; mismatched alignment would corrupt deferred-free bookkeeping.

## Test and Build Signals
The file uses `early_param` handlers and exports multiple symbols, including `memstart_addr` and `pgtable_cache`. Build/runtime behavior changes with `CONFIG_PPC_KUEP`, `CONFIG_PPC_KUAP`, and `CONFIG_KFENCE`.
