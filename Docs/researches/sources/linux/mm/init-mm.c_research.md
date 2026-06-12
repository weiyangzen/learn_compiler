# Research: sources/linux/mm/init-mm.c

## Purpose
`init-mm.c` defines the global kernel `init_mm` address-space descriptor and the helper that records initial kernel text/data/brk bounds. `init_mm` is the root `mm_struct` used for kernel page tables and kernel-space mappings before and outside normal process address spaces.

## Important APIs and Data Structures
The file defines `const struct vm_operations_struct vma_dummy_vm_ops` and `struct mm_struct init_mm`. `init_mm` initializes the maple-tree VMA store, kernel page directory `swapper_pg_dir`, users/count references, write-protect sequence counter, mmap lock, page-table lock, arg lock, mmlist, user namespace, optional per-VMA lock fields, optional scheduler mm-cid lock, and architecture-specific context through `INIT_MM_CONTEXT(init_mm)`. `setup_initial_init_mm()` stores `start_code`, `end_code`, `end_data`, and `brk`.

## Control Flow
There is no dynamic initialization routine in this file. Most state is set by static initializers at build/link time. `setup_initial_init_mm()` is called later by architecture or early boot code with linker/boot-derived kernel layout boundaries, and simply copies those addresses into the global `init_mm`.

## Dependencies
The file includes MM type, maple tree, lock, list, cpumask, mman, pgtable, atomic, namespace, IOMMU, and architecture MMU headers. It depends on Kconfig-specific fields guarded by `CONFIG_PER_VMA_LOCK` and `CONFIG_SCHED_MM_CID`.

## Integration Points
Many other MM files use `init_mm` when walking or modifying kernel page tables, including vmemmap remapping and KASAN shadow initialization in this work item. `vma_dummy_vm_ops` is referenced by internal VMA cleanup helpers in `internal.h` to neutralize VMA hooks after failed or closed mappings.

## Risks
Incorrect static initialization would break kernel page-table operations globally. The `mm_users` value of two and `mm_count` value of one are part of wider lifetime assumptions. Optional fields must stay synchronized with `struct mm_struct` layout under their Kconfig guards. `setup_initial_init_mm()` trusts its caller to supply correct kernel layout addresses.

## Test and Build Signals
Build signals are primarily structural: successful compilation across `CONFIG_PER_VMA_LOCK`, `CONFIG_SCHED_MM_CID`, and architecture `INIT_MM_CONTEXT` variants. Runtime failures would appear very early as page-table, VMA, or kernel mapping corruption. There are no direct self-tests in this file.
