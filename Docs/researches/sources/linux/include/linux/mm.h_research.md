# Research: sources/linux/include/linux/mm.h

## Purpose

This is the central public header for Linux core memory-management interfaces. It exposes initialization hooks, global memory accounting, VMA flags and helpers, fault handling structures, VMA operation callbacks, folio/page reference and mapping helpers, mmap/munmap/brk/madvise entry points, page-table insertion helpers, allocator/debug-page hooks, vmemmap and sparse-memory declarations, memory-failure APIs, and miscellaneous MM utilities.

## Important APIs/Data Structures

- Initialization and global state include `arch_mm_preinit()`, `mm_core_init_early()`, `mm_core_init()`, `init_mm_internals()`, `_totalram_pages`, `totalram_pages*()` helpers, `high_memory`, and VA randomization tunables.
- Address and page helpers include `PAGE_ALIGN*`, `PAGE_ALIGNED`, `page_to_virt`, `lm_alias`, `mm_zero_struct_page()`, `folio_page_idx()`, and `lru_to_folio()`.
- VMA flag infrastructure defines type-safe `vma_flag_t`, the VMA bit enum, legacy `VM_*` masks, `vma_flags_t` construction/test/set/clear/diff helpers, and VMA predicates such as anonymous, stack, heap, accessible, shared-maywrite, and temporary stack checks.
- Fault interfaces include `FAULT_FLAG_DEFAULT`, `fault_flag_allow_retry_first()`, `struct vm_fault`, and `struct vm_operations_struct` callbacks for open/close/mapped/split/mremap/mprotect/fault/huge_fault/map_pages/page_mkwrite/pfn_mkwrite/access/name/NUMA/userfaultfd operations.
- VMA tree helpers wrap maple-tree iteration and storage: `vma_find()`, `vma_next()`, `vma_prev()`, `vma_iter_clear_gfp()`, `vma_iter_bulk_store()`, `vma_iter_set()`, and iteration macros.
- Folio/page helpers cover compound order, folio size, mapcount, mapped state, virtual-to-page/folio conversion, reference get/put/release, page pin/unpin declarations, NUMA cpupid/access-time helpers, KASAN tag helpers, zone/node lookup, PFN conversion, and PTE/PMD/PUD creation helpers.
- Mapping and syscall-facing declarations include `do_mmap()`, `do_vmi_munmap()`, `do_munmap()`, `do_madvise()`, `vm_brk_flags()`, `vm_munmap()`, `vm_mmap()`, `vm_unmapped_area()`, stack expansion, VMA lookup, and page insertion/remap helpers.
- Late sections declare page poisoning/debug-pagealloc hooks, gate-area helpers, sparse/vmemmap population, hotplug vmemmap free, memory failure and soft offline APIs, page comparison/copy helpers, anonymous VMA naming, unaccepted memory support, mseal, shadow-stack status hooks, and page snapshot support.

## Control Flow

The header does not implement full MM algorithms, but it defines their shared call contracts. Page-fault flow fills a `struct vm_fault`, dispatches to a VMA's `vm_operations_struct` callback, and returns `VM_FAULT_*` status to architecture fault handlers. VMA mutation flows through explicit flag helpers that either initialize detached VMAs, require write-side VMA locking, or allow only narrowly permitted atomic flag updates. Mmap/munmap/brk/madvise flows are exposed as declarations that operate on `mm_struct`, `vma_iterator`, and address ranges. Folio lifetime flow uses reference increments for acquired pages and `folio_put()`/`put_page()` to release, falling into `__folio_put()` only when the count reaches zero.

## Dependencies

This file includes a large set of core kernel headers: argument handling, errno, MM debug, GFP, allocation tagging, bug/list/mmzone/rbtree/atomic/debug-lock/compiler/MM types, mmap locks, ranges, PFN helpers, percpu refcount, bit spinlocks, shrinkers, resources, page extensions, error pointers, page flags/refcounts, overflow checks, scheduler state, page-table primitives, KASAN, memory remap, slab, cacheinfo, RCU wait, bitmap/bitops, and IOMMU debug page allocation. It also includes architecture page and processor headers and conditionally depends on many `CONFIG_*` feature symbols.

## Integration Points

`mm.h` is included throughout core MM, filesystems, drivers, architecture fault handlers, procfs, memory hotplug, page allocator code, and user-facing memory syscalls. It is the common integration surface between `struct mm_struct`, `struct vm_area_struct`, page tables, folios/pages, VMA operation providers, device PFN mappings, userfaultfd, NUMA balancing, huge pages, memory failure, and debug allocation features.

## Risks

Because this is a central header, small changes have very high blast radius. VMA flag bit values and aliases are ABI-like within the kernel and must stay synchronized with trace/event flag decoding and architecture constraints. Locking assumptions are embedded in inline helpers; using detached-VMA helpers on attached VMAs or vice versa can race. Folio/page refcount helpers must avoid slab or large-kmalloc misuse and prevent overflow. Conditional stubs must preserve semantics across MMU/NOMMU, NUMA, KASAN, debug-pagealloc, memory-failure, and architecture configurations.

## Test/Build Signals

Build coverage must span multiple architectures and configurations because many sections are `CONFIG_*` dependent. Useful runtime signals include page-fault tests, mmap/munmap/mremap/mprotect/brk/madvise coverage, VMA merge/split and flag mutation tests, folio refcount/mapcount tests, GUP pin/unpin tests, page-table insertion/remap tests, NUMA balancing behavior, page poisoning/debug-pagealloc checks, vmemmap population/hotplug tests, memory failure injection, userfaultfd interactions, and KASAN-tagged builds.
