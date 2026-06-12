# Research: sources/linux/kernel/bpf/arena.c

## Purpose
`arena.c` implements `BPF_MAP_TYPE_ARENA`, a sparse shared virtual memory arena between BPF programs and user space. It manages a 4GB addressable arena, maps allocated pages into kernel vmalloc space and user VMAs, exposes mmap/direct-value operations, and registers arena allocation/free/reserve kfuncs.

## Important APIs/Data Structures
- `struct bpf_arena`: embeds `struct bpf_map`, user address range, kernel `vm_struct`, free-page `range_tree`, arena locks, VMA list, deferred free work, and pending free spans.
- `struct arena_free_span`: llist node for non-sleepable deferred frees.
- Map ops: `arena_map_alloc()`, `arena_map_free()`, `arena_map_mmap()`, `arena_get_unmapped_area()`, `arena_map_direct_value_addr()`, and unsupported lookup/update/queue-style methods.
- VM ops: `arena_vm_open()`, `arena_vm_close()`, `arena_vm_fault()`, `arena_vm_may_split()`, and `arena_vm_mremap()`.
- Page management: `arena_alloc_pages()`, `arena_free_pages()`, `arena_reserve_pages()`, `zap_pages()`, `apply_range_set_cb()`, and `apply_range_clear_cb()`.
- Kfuncs: `bpf_arena_alloc_pages()`, `bpf_arena_free_pages()`, `bpf_arena_reserve_pages()`, plus non-sleepable variants.

## Control Flow
Map creation validates arena-only attributes, requires `BPF_F_MMAPABLE`, enforces a max 4GB range and 32-bit boundary constraints, allocates a sparse kernel VM area, initializes a range tree of free pages, and pre-populates page table levels except PTEs. User `mmap()` chooses or verifies the arena user range, records the VMA, and installs fault handlers. A user page fault either maps an already allocated kernel page or allocates a page unless `BPF_F_SEGV_ON_FAULT` requests SIGSEGV.

BPF programs allocate pages through kfuncs. `arena_alloc_pages()` reserves a range in the `range_tree`, allocates pages in batches, maps them into the kernel vmalloc arena, flushes vmap cache, and returns a user-style pointer. Freeing clears kernel PTEs, flushes TLBs, zaps user mappings, frees pages, and returns the range to the tree. Non-sleepable frees enqueue spans for irq work and process workqueue cleanup.

## Dependencies
- BPF map core, BTF kfunc registration, JIT arena support (`bpf_jit_supports_arena()`), and BPF stream reporting.
- Memory-management APIs: vmalloc areas, page table walking, user VMA operations, TLB/cache flushes, memcg charging, and mmap address selection.
- `range_tree` for sparse free-range tracking.
- RCU/workqueue/irq_work/llist infrastructure for deferred frees.

## Integration Points
- Built by `kernel/bpf/Makefile` only for `CONFIG_BPF_SYSCALL` with MMU and 64-bit enabled.
- Exposes `arena_map_ops` to the BPF map type registry.
- Registers BTF kfunc IDs at `late_initcall`.
- BPF JITs use `bpf_arena_get_kern_vm_start()` and arena violation reporting to handle arena accesses.

## Risks
- Correctness depends on lower-32-bit pointer arithmetic and ensuring user VMAs do not cross 32-bit boundaries.
- Page table manipulation, TLB flushing, and user VMA zapping must stay ordered to avoid stale mappings or use-after-free.
- Deferred non-sleepable frees can intentionally leak pages until arena destruction if span allocation fails.
- The inspected snapshot has a duplicate `unsigned long flags;` declaration in `arena_alloc_pages()`, which is a compile-time risk.

## Test/Build Signals
- Build with `CONFIG_BPF_SYSCALL=y`, `CONFIG_MMU=y`, and `CONFIG_64BIT=y`.
- Runtime tests should cover mmap with fixed and kernel-selected addresses, user faults, `BPF_F_SEGV_ON_FAULT`, BPF kfunc allocation/free/reserve, non-sleepable paths, multi-process mappings, VMA close, and arena destruction with pending frees.
- JIT tests should validate generated arena access and violation reporting.
