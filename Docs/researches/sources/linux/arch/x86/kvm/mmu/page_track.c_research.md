# Research: sources/linux/arch/x86/kvm/mmu/page_track.c

## Purpose
`page_track.c` implements KVM x86 guest-page write tracking. It allocates per-memslot metadata for tracked GFNs, toggles MMU write protection so writes trap, and optionally fans write/remove notifications out to external page-track users.

## Important APIs/data structures
- `kvm_page_track_write_tracking_enabled()` decides whether tracking metadata is needed based on external tracking, shadow roots, and `tdp_enabled`.
- `kvm_page_track_create_memslot()`, `kvm_page_track_write_tracking_alloc()`, and `kvm_page_track_free_memslot()` manage `slot->arch.gfn_write_track`.
- `__kvm_write_track_add_gfn()` / `__kvm_write_track_remove_gfn()` update per-GFN counters, disallow/allow large pages, and write-protect tracked pages.
- `kvm_gfn_is_write_tracked()` queries tracking state.
- Under `CONFIG_KVM_EXTERNAL_WRITE_TRACKING`, `kvm_page_track_register_notifier()`, `kvm_page_track_unregister_notifier()`, `__kvm_page_track_write()`, and `kvm_page_track_delete_slot()` manage `kvm->arch.track_notifier_head` and SRCU-protected callbacks.
- Key state is stored in `kvm->arch.external_write_tracking_enabled`, `kvm_page_track_notifier_head`, and per-slot `gfn_write_track` arrays indexed by `gfn_to_index()`.

## Control flow
- Memslot creation calls `kvm_page_track_create_memslot()`, which allocates tracking storage only if write tracking is active for the VM.
- Adding a tracked GFN enters via `kvm_write_track_add_gfn()`: take `kvm->srcu`, resolve the memslot, take `mmu_lock`, increment the per-GFN count, block huge-page use, write-protect the mapping, and flush remote TLBs if protection changed.
- Removing a tracked GFN mirrors the above and re-allows large pages after the count drops.
- External notifier registration lazily enables write tracking for all existing memslots, then inserts the notifier under `mmu_lock`; unregister waits for SRCU readers to drain before dropping the VM reference.
- When an emulated write completes, `__kvm_page_track_write()` walks the notifier hlist under SRCU and invokes `track_write()` callbacks. Slot deletion similarly invokes `track_remove_region()`.

## Dependencies
- Includes `mmu.h` and `mmu_internal.h` for write-protect, lpage, and MMU helpers.
- Relies on `linux/kvm_host.h` structures, SRCU, `hlist`, `mmu_lock`, `slots_lock`, and `slots_arch_lock`.
- Conditional behavior depends on `CONFIG_KVM_EXTERNAL_WRITE_TRACKING` and `tdp_enabled`.

## Integration points
- Called from memslot lifecycle code to allocate/free tracking arrays.
- Interacts with the MMU through `kvm_mmu_gfn_disallow_lpage()`, `kvm_mmu_slot_gfn_write_protect()`, `kvm_mmu_gfn_allow_lpage()`, and TLB flush helpers.
- `page_track.h` exposes wrappers used by fault/emulation paths so page tracking and internal MMU write tracking both observe guest writes.
- External subsystems can register notifier nodes through exported GPL symbols.

## Risks
- Count underflow/overflow is guarded with `WARN_ON_ONCE`, but logic bugs could silently desynchronize tracking and lpage eligibility.
- External tracking enablement intentionally leaks partial allocations on failure until memslots are destroyed; that is a deliberate recovery tradeoff.
- Correctness depends on lock ordering and SRCU grace periods; misuse would race notifier removal against callbacks.
- TDX VMs reject external write tracking, so callers must handle `-EOPNOTSUPP`.

## Test/build signals
- Build-time coverage comes from `CONFIG_KVM_EXTERNAL_WRITE_TRACKING` stubs in the header.
- Runtime assertions use `lockdep_assert_*`, `KVM_BUG_ON`, and `WARN_ON_ONCE`.
- The file exports notifier and add/remove entry points with `EXPORT_SYMBOL_GPL`, indicating external in-kernel consumers are expected.
