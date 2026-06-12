# Research: sources/linux/virt/kvm/pfncache.c

## Purpose

`pfncache.c` implements KVM's `gfn_to_pfn_cache`, a small cache for translating a guest physical address or userspace host virtual address to a PFN and optional kernel mapping. It is designed for KVM-internal accesses that repeatedly touch a single page while remaining coherent with memslot changes and MMU notifier invalidations.

## Important APIs/Data Structures

- `struct gfn_to_pfn_cache` fields used here include:
  - `kvm`, `gpa`, `uhva`, `memslot`, `generation`
  - `pfn`, `khva`
  - `active`, `valid`
  - `lock`, `refresh_lock`, and `list`
- Public functions:
  - `gfn_to_pfn_cache_invalidate_start()`
  - `kvm_gpc_check()`
  - `kvm_gpc_init()`
  - `kvm_gpc_refresh()`
  - `kvm_gpc_activate()`
  - `kvm_gpc_activate_hva()`
  - `kvm_gpc_deactivate()`
- Internal helpers:
  - `hva_to_pfn_retry()`
  - `__kvm_gpc_refresh()`
  - `gpc_map()` / `gpc_unmap()`
  - `mmu_notifier_retry_cache()`

## Control Flow

Initialization sets the cache inactive and invalid, with error GPA/HVA/PFN sentinels. Activation validates that the requested length fits within one page, adds the cache to `kvm->gpc_list`, marks it active, and refreshes it either from a GPA or an HVA.

Refresh is serialized by `refresh_lock` and updates the GPA/HVA generation state under `gpc->lock`. If the HVA changed or the PFN is invalid, it invalidates the cache and calls `hva_to_pfn_retry()`. That helper drops the write lock while performing GUP and mapping operations that may sleep, then reacquires it and retries if an MMU notifier raced with the lookup. On success it installs the PFN and kernel virtual address and releases the temporary page reference.

MMU notifier invalidation scans `kvm->gpc_list` under `gpc_lock`. Any valid cache whose `uhva` falls inside the invalidated host range is marked invalid under its write lock. Deactivation clears `active` and `valid`, removes the cache from the VM list, resets the PFN/KHVA, and unmaps the old mapping.

## Dependencies

- `kvm_mm.h` exposes the invalidation hook to common MMU notifier code.
- `kvm_main.c` provides `hva_to_pfn()`, page release helpers, memslot generation, and `kvm_memslots()`.
- Highmem and I/O mapping APIs provide `kmap()`, `kunmap()`, `memremap()`, and `memunmap()`.
- MMU notifier sequencing depends on `kvm->mn_active_invalidate_count` and `kvm->mmu_invalidate_seq`.

## Integration Points

- VM creation initializes `kvm->gpc_list` and `kvm->gpc_lock` in `kvm_main.c`.
- MMU notifier start calls `gfn_to_pfn_cache_invalidate_start()` when `CONFIG_HAVE_KVM_PFNCACHE` is enabled.
- Architecture code can use activated caches to speed recurring guest-memory accesses.
- GPA-based caches depend on memslot generations; HVA-based caches bypass memslot lookup but still use MMU notifier protection.

## Risks

- Cached ranges must fit in a single page; callers passing larger lengths get invalid checks or `-EINVAL`.
- The source contains a duplicated `old_uhva` declaration in `__kvm_gpc_refresh()`, which is a compile-time hazard in this snapshot.
- Lock ordering is delicate: `refresh_lock` serializes refresh/deactivate while `gpc->lock` protects fast readers and cache state; sleeping map/unmap work must occur outside the rwlock.
- If a cache is removed from `gpc_list`, it loses MMU notifier protection and must force a fresh PFN lookup on reactivation.
- I/O PFNs without `struct page` require `CONFIG_HAS_IOMEM`; otherwise mapping can fail.

## Test/Build Signals

- Build requires `CONFIG_HAVE_KVM_PFNCACHE`; otherwise the invalidation hook in `kvm_mm.h` is a no-op.
- Compile signal: the duplicated `old_uhva` local declaration should be fixed or this file will not compile as C.
- Functional tests should exercise activation by GPA and HVA, refresh across memslot generation changes, MMU notifier invalidation, deactivation, and PFN changes that require unmapping old mappings.
