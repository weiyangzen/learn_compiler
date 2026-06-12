# Research: sources/linux/arch/powerpc/mm/book3s64/mmu_context.c

## Purpose
Manages Book3S64 address-space context IDs and per-`mm_struct` MMU context lifetime for both hash and radix modes. It handles allocation, fork or exec initialization, teardown, per-mode process-table setup, and cleanup of page-table fragment caches.

## Important APIs/Data Structures
- `init_new_context()` and `destroy_context()`: top-level lifecycle entry points for an MM context.
- Hash-specific helpers: `hash__reserve_context_id()`, `hash__alloc_context_id()`, `hash__init_new_context()`, `hash__setup_new_exec()`.
- Radix-specific helpers: `radix__init_new_context()`, `radix__switch_mmu_context()`.
- Shared lifetime helpers: `destroy_contexts()`, `destroy_pagetable_cache()`, `arch_exit_mmap()`.
- `mmu_context_ida`: the allocator backing both hash context IDs and radix PIDs.

## Control Flow
`init_new_context()` branches on `radix_enabled()`. In hash mode it allocates `hash_context`, copies or initializes slice and subpage-protection state, reallocates the extended context-ID array, and initializes pkeys. In radix mode it allocates a PID, writes the process table entry pointing at the MM's PGD, and orders that write before any hardware PID use. Both paths then populate common fragment-cache pointers, initialize IOMMU list state when configured, and clear CPU or coprocessor counters. Teardown reverses the process: `arch_exit_mmap()` clears radix process-table entries before full-mm flushes, `destroy_context()` frees subpage protection or hash context state as needed, and `destroy_pagetable_cache()` drops any deferred PTE or PMD fragment allocations.

## Dependencies
- Calls into `pkeys.c` through `pkey_mm_init()`.
- Initializes IOMMU list state through `mm_iommu_init()` from `iommu_api.c` when enabled.
- Uses `internal.h` only for shared local includes; the main mode-specific integration is with hash slice or radix process-table management visible in other files.

## Integration Points
- `hash_utils.c` and `radix_pgtable.c` depend on the context fields this file initializes, especially `mm->context.id`, `hash_context`, and process-table state.
- CPU-hotplug cleanup uses `cleanup_cpu_mmu_context()` to clear `mm_cpumask` state and flush local TLBs.
- Exported helpers allow other code to reserve or destroy IDs directly in special cases.

## Risks
- Hash mode carries an array of extended IDs; the reallocation path must avoid freeing preexisting IDs on partial failure.
- Radix mode writes hardware-visible process table entries before the task can run, so barrier placement is part of correctness.
- Fragment-cache cleanup depends on reference-counted page-table fragments; leaks or double-drops would corrupt allocator state late in MM teardown.

## Test/Build Signals
- `hash__alloc_context_id()` and `__destroy_context()` are exported, which exposes their behavior to code outside this file.
- Warnings fire when reserved IDs cannot be allocated or when IOMMU preregistration outlives the MM.
- The active code surface changes significantly under `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_PPC_RADIX_MMU`, `CONFIG_SPAPR_TCE_IOMMU`, and CPU-hotplug support.
