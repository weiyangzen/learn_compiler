# Research: sources/linux/include/linux/mm_types.h

## Purpose
This header is the central type contract for Linux memory-management state. It defines physical-page descriptors, folios, page-table descriptors, virtual memory areas, process address-space state, fault result flags, get-user-pages flags, and selected per-mm flags. Most VM code depends on these definitions without owning their implementation.

## Important APIs/data structures
- `struct page` describes a physical page frame with flag storage, page-cache/LRU or allocator overlays, mapcount/type tracking, refcounting, optional memcg, virtual-address, and sanitizer metadata.
- `struct folio` is the larger page/compound-page abstraction overlaid with `struct page`; `FOLIO_MATCH()` static assertions enforce layout compatibility.
- `struct ptdesc` overlays `struct page` for page-table pages and exposes page-table-specific fields such as `ptl`, `pt_mm`, `pt_rcu_head`, and HugeTLB share counts.
- `struct vm_area_struct` records a virtual mapping range, flags, protection, file or anonymous backing, operations, anon-vma links, userfaultfd context, NUMA state, and optional per-VMA lock metadata.
- `struct mm_struct` records a process address space: VMA maple tree, mmap bases, `pgd`, reference counts, `mmap_lock`, page-table lock, RSS counters, code/data/stack ranges, arch context, notifier subscriptions, TLB state, KSM/LRU-gen state, and a flexible CPU mask tail.
- Helper types and flags include `swp_entry_t`, `softleaf_t`, `vma_flags_t`, `mm_flags_t`, `vm_fault_t`, `enum vm_fault_reason`, `enum fault_flag`, `zap_flags_t`, and `cydp_t`.

## Control flow
The header itself has little executable control flow, but it defines the state transitions used by the VM. Page and folio lifetimes flow through refcounts, mapcounts, LRU links, and compound-page overlays. VMA setup flows through `struct vm_area_desc` and optional `struct mmap_action` for follow-up remap or page mapping work. Fault handling returns `vm_fault_t` bitmasks so the core fault path can distinguish retry, OOM, signal, COW, DAX sync, and major/minor outcomes. TLB tear-down code uses `encoded_page` helpers to pass pages plus delayed-rmap or multi-page metadata.

## Dependencies
The file includes MM task types, reference counting, list/rbtree/maple-tree, rwsem, completion, CPU masks, uprobes, RCU, page-flag layout, workqueues, sequence counters, percpu counters, bitmaps, and arch `mmu.h`. It forward-declares several high-level objects (`address_space`, `mem_cgroup`, `futex_private_hash`, `mmu_gather`, `vm_fault`) to avoid including their full definitions.

## Integration points
This header is consumed by nearly all VM, scheduler, filesystem, device-memory, fault, and process-exit code. `mm_struct` integrates with mmap locking, MMU notifiers, rmap, futex private hashes, uprobes, memcg, NUMA balancing, KSM, LRU generation, and architecture context switching. `vm_area_struct` integrates with file `vm_operations_struct`, userfaultfd, anon-vma/rmap, PFNMAP tracking, and page-fault dispatch. `struct page`, `folio`, and `ptdesc` are layout-sensitive integration points for allocators, page cache, slab, page tables, memcg, and device memory.

## Risks
The largest risk is layout coupling: `struct folio` and `struct ptdesc` intentionally alias `struct page`, so field movement can silently break code unless static assertions are kept current. Many fields are protected by specific locks or require accessor APIs; direct access to refcounts, mapcounts, VMA flags, or mm flags can break concurrency rules. Configuration-dependent fields change ABI-like layout inside the kernel, so feature combinations such as memcg, per-VMA locking, KMSAN, THP, and scheduler MM CID need build coverage.

## Test/build signals
Useful signals are full kernel builds across representative configs, especially with `CONFIG_MMU`, `CONFIG_PER_VMA_LOCK`, `CONFIG_MEMCG`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_NUMA_BALANCING`, `CONFIG_MMU_NOTIFIER`, `CONFIG_KMSAN`, and 32-bit builds. Compile-time `static_assert()` failures are intentional layout guards. Runtime coverage should include page faults, fork/exit, mmap/munmap/mremap, THP split/collapse, GUP/FOLL_PIN paths, swap, page-table freeing, and memory cgroup accounting.
