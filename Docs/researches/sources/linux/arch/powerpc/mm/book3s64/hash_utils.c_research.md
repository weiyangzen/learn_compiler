# Research: sources/linux/arch/powerpc/mm/book3s64/hash_utils.c

## Purpose
This is the central hash-MMU orchestration file for Book3S64. It owns page-size policy, early boot initialization, hash table sizing and creation, fault dispatch, hash preloading, flush helpers, stress hooks, debugfs controls, and several subsystem-wide globals consumed by the rest of the hash implementation.

## Important APIs/Data Structures
- Global configuration and state: `mmu_hash_ops`, `htab_address`, `htab_hash_mask`, `mmu_linear_psize`, `mmu_vmalloc_psize`, `mmu_kernel_ssize`, `hpte_page_sizes[]`.
- Early-init flow: `hash__setup_initial_memory_limit()`, `hash__early_init_devtree()`, `hash__early_init_mmu()`, `hash__early_init_mmu_secondary()`, `htab_initialize()`, `htab_init_page_sizes()`.
- Fault and preload flow: `hash_page_mm()`, `hash_page()`, `do_hash_fault`, `__update_mmu_cache()`, `hash_preload()`.
- Flush and insertion helpers: `flush_hash_page()`, `flush_hash_hugepage()`, `flush_hash_range()`, `hpte_insert_repeating()`, `pte_get_hash_gslot()`.
- Operational knobs: debug-pagealloc and KFENCE helpers, HPT stress machinery, and `hpt_order` debugfs support.

## Control Flow
Boot starts by scanning the device tree for segment and page-size capabilities, selecting linear, virtual, I/O, and vmemmap page sizes, then choosing a backend such as `hpte_init_native()` before building the initial hash table and bolted linear mappings. After boot, hash faults arrive through `do_hash_fault`, which decodes DSISR and address region, then calls `hash_page_mm()`. That function resolves the effective page size and VSID, finds the Linux PTE or PMD, routes THP or hugetlb mappings to the hugepage helpers, demotes segments when 64K mappings are incompatible, and finally dispatches to `__hash_page_64K()` or `__hash_page_4K()`. Separately, `__update_mmu_cache()` opportunistically preloads HPTEs after successful Linux faults. Flush helpers reconstruct global HPTE slots from stored PTE metadata and delegate invalidation to the active backend. Debug, stress, and resizing paths hang off the same shared globals and backend hooks.

## Dependencies
- Calls into the backend installed by `hash_native.c` or platform-specific alternatives through `mmu_hash_ops`.
- Dispatches to `hash_64k.c`, `hash_hugepage.c`, `hugetlbpage.c`, `hash_pgtable.c`, and `hash_tlb.c`.
- Exposes page-size and table-geometry globals that many other listed files consume.

## Integration Points
- `pgtable.c`, `hash_pgtable.c`, and `hash_tlb.c` all rely on the globals initialized here.
- `mmu_context.c` and `pkeys.c` intersect with this file through context-local page-size policy and access-key flags applied during fault handling.
- Memory hotplug, sparsemem, debug-pagealloc, and KFENCE all use helper paths defined here to keep the hash table synchronized with kernel mappings.

## Risks
- This file is effectively the control plane for hash MMU mode, so partial initialization leaves many exported globals in unusable states.
- Fault handling spans user, vmalloc, and I/O regions with different page-size rules; mistakes in region selection or demotion logic can mis-hash mappings rather than simply fail cleanly.
- Several paths intentionally run with interrupts disabled and manipulate busy bits; the code assumes strict ordering to avoid deadlocks with perf interrupts or parallel hash faults.

## Test/Build Signals
- Multiple `EXPORT_SYMBOL_GPL()` declarations indicate externally consumed runtime entry points.
- `machine_device_initcall(pseries, hash64_debugfs)` exposes a debugfs control surface on supported systems.
- Failure and observability signals include `hash_failure_debug()` logs, page-size and HPT-size `pr_info()` output during early boot, and conditional stress mode through `internal.h` static keys.
