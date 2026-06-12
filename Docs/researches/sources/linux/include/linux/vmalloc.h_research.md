# Research: sources/linux/include/linux/vmalloc.h

## Purpose
This header declares the kernel virtual memory allocation and mapping API. It defines vmalloc/vmap flags, allocation descriptors, high-level driver APIs, lower-level area management hooks, architecture huge-vmap overrides, and MMU/SMP-specific helpers.

## Important APIs/data structures
- `struct vm_struct` describes an allocated vmalloc/vmap/ioremap area, including address, size, flags, backing pages, physical address, caller, and requested size.
- `struct vmap_area` tracks virtual address ranges in rbtrees/lists and represents either free-space metadata or a busy `vm_struct`.
- Flags such as `VM_IOREMAP`, `VM_ALLOC`, `VM_MAP`, `VM_USERMAP`, `VM_NO_GUARD`, `VM_FLUSH_RESET_PERMS`, `VM_ALLOW_HUGE_VMAP`, and `VM_SPARSE` define mapping behavior.
- High-level APIs include `vmalloc()`, `vzalloc()`, `vmalloc_user()`, node/32-bit variants, `__vmalloc*()`, `vmalloc_array()`, `vcalloc()`, `vrealloc()`, `vfree()`, `vmap()`, `vmap_pfn()`, and `vunmap()`.
- Low-level APIs include `get_vm_area*()`, `free_vm_area()`, `remove_vm_area()`, `find_vm_area()`, `find_vmap_area()`, page mapping functions, purge notifiers, and early boot registration.

## Control flow
Callers request virtually contiguous memory through vmalloc wrappers, which route through allocation hooks to the `_noprof` implementations. The implementation reserves a virtual range, backs it with pages or PFNs, maps them with architecture page-table helpers, and returns a virtual address. Unmap/free paths remove mappings, optionally reset permissions, flush aliases/TLBs, and free backing page arrays depending on flags.

## Dependencies
The header depends on allocation tagging, scheduler types, spinlocks, lists, lockless lists, rbtrees, overflow helpers, `asm/page.h`, and `asm/vmalloc.h`. MMU-specific declarations require `VMALLOC_START/END` and page-table types from architecture code.

## Integration points
Drivers use vmalloc for large non-contiguous allocations and `vmap()` for mapping page arrays. `remap_vmalloc_range*()` exposes vmalloc memory to userspace VMAs. KASAN, kmemleak, direct-map permission reset, per-CPU allocation, `/proc/kcore`, and architecture huge-vmap support all integrate through this header.

## Risks
`VM_NO_GUARD` disables guard pages and can hide overflows. Low-level area APIs are explicitly not for general driver use and can break allocator invariants. Huge-vmap detection only reflects vmalloc-layer physical page order, not guaranteed page-table entry size. Atomic-context frees are constrained when permission reset and TLB flushing are required.

## Test/build signals
Build coverage should include MMU and NOMMU, SMP and UP, KASAN vmalloc modes, huge-vmalloc architectures, and per-CPU vm areas. Runtime signals include vmalloc stress tests, vmap/vunmap alias flushing, remap-to-userspace tests, KASAN shadow behavior, and `/proc/kcore` reads.
