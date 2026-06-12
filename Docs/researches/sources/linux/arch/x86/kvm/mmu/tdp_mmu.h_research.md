# Research: sources/linux/arch/x86/kvm/mmu/tdp_mmu.h

## Purpose
`tdp_mmu.h` is the public interface for the x86 TDP MMU implementation. It declares lifecycle hooks, root selection helpers, range operations, lockless walk wrappers, and feature predicates needed by the rest of KVM.

## Important APIs/data structures
- Lifecycle and root APIs: `kvm_mmu_init_tdp_mmu()`, `kvm_mmu_uninit_tdp_mmu()`, `kvm_tdp_mmu_alloc_root()`, `kvm_tdp_mmu_get_root()`, `kvm_tdp_mmu_put_root()`.
- Root-type enum `enum kvm_tdp_mmu_root_types` distinguishes direct, mirror, invalid, and combined root sets.
- Helpers `kvm_gfn_range_filter_to_root_types()`, `tdp_mmu_get_root_for_fault()`, and `tdp_mmu_get_root()` map faults and range filters to actual roots.
- Range and maintenance declarations cover zapping, invalidation, map, unmap, age/test-age, dirty clearing, write-protect, split/recover huge pages, and lockless walk accessors.
- `is_tdp_mmu_page()` is config-gated for x86_64.

## Control flow
- The header itself is declarative, but its inlines encode policy:
- `kvm_gfn_range_filter_to_root_types()` maps shared/private filters to direct vs. mirror roots and collapses to direct-only when mirrored TDP is unsupported.
- `tdp_mmu_get_root_for_fault()` selects the mirror root for private/indirect addresses and the direct root otherwise.
- `kvm_tdp_mmu_walk_lockless_begin()` / `_end()` wrap RCU read-side sections required by lockless walkers.

## Dependencies
- Requires `linux/kvm_host.h` and `spte.h`.
- Assumes mirrored TDP support, private/shared address distinction, and x86_64-only TDP pages are defined elsewhere.

## Integration points
- Included by the common x86 MMU code and fast page fault path.
- Serves as the stable declaration layer between the rest of KVM and `tdp_mmu.c`.

## Risks
- Root-type filtering is part of the private/shared memory correctness model; mistakes here would apply operations to the wrong root set.
- The lockless walk wrappers are light-weight, so callers must still honor the stronger contracts documented by `tdp_mmu.c`.

## Test/build signals
- Compile-time gating of `is_tdp_mmu_page()` avoids exposing TDP-only assumptions on 32-bit builds.
- `WARN_ON_ONCE(!ret)` in the root-filter helper catches impossible filter combinations early.
