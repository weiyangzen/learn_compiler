# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/mm.c

## Purpose
This file owns the nVHE hyp stage-1 virtual address space after early boot. It allocates private VA ranges, creates hyp mappings, backs the `hyp_vmemmap`, manages per-CPU fixmap/fixblock slots, builds the idmap region, allocates guarded stacks, and refills EL2 memcaches from host-donated pages.

## Important APIs/data structures
- `struct kvm_pgtable pkvm_pgtable` and `pkvm_pgd_lock` are the global hyp stage-1 page-table state.
- `hyp_memory[]` and `hyp_memblock_nr` describe memory regions available to EL2.
- `pkvm_alloc_private_va_range()`, `__pkvm_create_private_mapping()`, `pkvm_create_mappings()`, and `hyp_back_vmemmap()` are the main mapping helpers.
- Fixmap APIs are `hyp_fixmap_map()/unmap()`, `hyp_fixblock_map()/unmap()`, and `hyp_create_fixmap()`.
- `hyp_create_idmap()` computes the split between idmap, IO map, and vmemmap virtual regions.
- `pkvm_create_stack()` allocates a guard-page-backed hyp stack, and `refill_memcache()` donates host pages into a local hyp memcache.

## Control flow
- Mapping helpers either reserve private VA space above `__io_map_base` or reuse existing kernel-linked hyp VAs, then insert entries into `pkvm_pgtable` under `pkvm_pgd_lock`.
- `hyp_back_vmemmap()` iterates memblock regions and maps a backing allocation over the hyp page metadata array.
- Fixmap creation walks the live page tables to locate PTEs that can later be edited directly without further allocations; fixblock extends this to PMD-sized windows on small-page builds.
- Stack creation reserves twice the stack size, maps only the upper half, and leaves the lower half unmapped so `NVHE_STACK_SHIFT` can be used for overflow detection.
- `refill_memcache()` repeatedly donates pages from a host-provided memcache into EL2 ownership and pushes them into a local memcache.

## Dependencies
- Depends on KVM page-table helpers, `page_alloc.c` pools, and ownership transitions from `mem_protect.c`.
- Uses per-CPU state and vector slot helpers from generic arm64 KVM code.
- The TLB invalidation sequence in `fixmap_clear_slot()` depends on low-level TLBI helpers from `tlb.c`-adjacent infrastructure.

## Integration points
- `setup.c` uses this file heavily while rebuilding the full hyp mappings during pKVM initialization.
- `mem_protect.c` uses fixmap/fixblock helpers for cache maintenance and page poisoning on guest-owned memory.
- `host.S` and `stacktrace.c` depend on the guarded stack layout guarantees established by `pkvm_create_stack()`.

## Risks
- `__io_map_base` and `__hyp_vmemmap` define the usable hyp VA layout; exhaustion or overlap would corrupt later private mappings.
- The fixmap code intentionally edits PTEs in place and relies on careful TLB invalidation to avoid break-before-make hazards across CPUs.
- `refill_memcache()` crosses ownership domains, so any mismatch with host memcache accounting can leak or strand pages.

## Test/build signals
- `WARN_ON()` checks guard assumptions such as exact-size page allocations and fixblock creation semantics.
- `HAS_FIXBLOCK` depends on `PAGE_SHIFT < 16`, so the active implementation changes with page size configuration.
- Comments reference concrete architecture errata and TLBI requirements, which are the main correctness signals for the in-place fixmap path.
