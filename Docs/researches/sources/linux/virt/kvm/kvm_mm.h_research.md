# Research: sources/linux/virt/kvm/kvm_mm.h

## Purpose

`kvm_mm.h` is a small internal memory-management header for common KVM code. It abstracts the type of `kvm->mmu_lock`, defines the `kvm_follow_pfn` argument bundle for HVA-to-PFN resolution, and exposes optional guest-memfd and PFN-cache hooks with compile-time stubs.

## Important APIs/Data Structures

- MMU lock macros:
  - `KVM_MMU_LOCK_INIT(kvm)`
  - `KVM_MMU_LOCK(kvm)`
  - `KVM_MMU_UNLOCK(kvm)`
- `struct kvm_follow_pfn` describes a PFN lookup request:
  - `slot`, `gfn`, `hva`
  - `flags` for `FOLL_*` behavior
  - `pin`
  - optional `map_writable`
  - output `refcounted_page`
- `hva_to_pfn()` resolves a host virtual address to a KVM PFN.
- Optional PFN-cache hook:
  - `gfn_to_pfn_cache_invalidate_start()`
- Optional guest-memfd APIs:
  - `kvm_gmem_init()`, `kvm_gmem_exit()`
  - `kvm_gmem_create()`
  - `kvm_gmem_bind()`
  - `kvm_gmem_unbind()`

## Control Flow

At compile time, `KVM_HAVE_MMU_RWLOCK` selects whether common code treats `kvm->mmu_lock` as a write side of an rwlock or as a spinlock. Call sites use the macros and avoid architecture-specific `#ifdef` blocks.

Feature configuration selects real declarations or inline stubs. Without `CONFIG_HAVE_KVM_PFNCACHE`, PFN-cache invalidation compiles to an empty function. Without `CONFIG_KVM_GUEST_MEMFD`, guest-memfd initialization succeeds as a no-op, while bind/unbind stubs warn and fail because they should not be reached without guest-memfd support.

## Dependencies

- Relies on `struct kvm`, `struct kvm_memory_slot`, `gfn_t`, `gpa_t`, `hva_t`, `kvm_pfn_t`, and `struct page` from KVM and mm headers included by users.
- Depends on `CONFIG_HAVE_KVM_PFNCACHE`, `CONFIG_KVM_GUEST_MEMFD`, and `KVM_HAVE_MMU_RWLOCK`.
- Implementations live in `kvm_main.c`, `pfncache.c`, and `guest_memfd.c`.

## Integration Points

- `kvm_main.c` uses the MMU lock macros around notifier and memslot invalidation paths.
- `guest_memfd.c` uses `KVM_MMU_LOCK()` and invalidation helpers to zap mappings for private/shared guest memory.
- `pfncache.c` implements the PFN-cache invalidation declaration.
- Architecture code can use `struct kvm_follow_pfn` to request PFNs through the common resolver.

## Risks

- The lock macros hide different lock types; callers must use only common semantics valid for both spinlocks and write-locked rwlocks.
- `struct kvm_follow_pfn.pin` has strong lifetime implications: pinned pages are required for direct kernel mappings that can outlive MMU notifier protection.
- Guest-memfd stubs intentionally warn on bind/unbind; reaching them indicates a config or caller bug.
- Callers must provide `refcounted_page` storage to `hva_to_pfn()` or the implementation warns and fails.

## Test/Build Signals

- Build matrix should cover `KVM_HAVE_MMU_RWLOCK` and non-rwlock architectures.
- Builds with and without `CONFIG_HAVE_KVM_PFNCACHE` should compile the same common notifier call sites.
- Builds with and without `CONFIG_KVM_GUEST_MEMFD` should verify no undefined guest-memfd references and that unsupported paths fail through stubs.
