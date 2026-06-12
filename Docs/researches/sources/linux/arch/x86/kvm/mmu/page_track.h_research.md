# Research: sources/linux/arch/x86/kvm/mmu/page_track.h

## Purpose
`page_track.h` is the public x86 KVM page-tracking interface. It declares memslot allocation helpers, GFN write-track operations, notifier hooks, and the combined `kvm_page_track_write()` wrapper that feeds both external users and KVM’s internal MMU tracking.

## Important APIs/data structures
- Declarations for `kvm_page_track_write_tracking_enabled()`, `kvm_page_track_write_tracking_alloc()`, `kvm_page_track_create_memslot()`, and `kvm_page_track_free_memslot()`.
- Declarations for `__kvm_write_track_add_gfn()`, `__kvm_write_track_remove_gfn()`, and `kvm_gfn_is_write_tracked()`.
- Under `CONFIG_KVM_EXTERNAL_WRITE_TRACKING`, declares `kvm_page_track_init()`, `kvm_page_track_cleanup()`, `__kvm_page_track_write()`, and `kvm_page_track_delete_slot()`.
- `kvm_page_track_has_external_user()` checks `kvm->arch.track_notifier_head.track_notifier_list`.
- `kvm_page_track_write()` is the key inline integration wrapper.

## Control flow
- Most of the header is API declaration plus config-dependent inline stubs.
- If external write tracking is disabled in the build, init/cleanup/write/delete become no-ops and `kvm_page_track_has_external_user()` always returns `false`.
- `kvm_page_track_write()` always invokes `__kvm_page_track_write(vcpu->kvm, ...)` first, then `kvm_mmu_track_write(vcpu, ...)`, ensuring external notifiers and MMU synchronization both observe emulated writes.

## Dependencies
- Pulls in `linux/kvm_host.h` for `struct kvm`, `struct kvm_vcpu`, and `struct kvm_memory_slot`.
- Pulls in `asm/kvm_page_track.h` for notifier structure definitions shared with users of the tracking API.

## Integration points
- Included by MMU, emulation, and memslot code that needs to allocate tracking arrays or notify write tracking.
- The inline write wrapper is a direct bridge from emulation paths into both external page trackers and KVM’s own MMU dirty/write tracking machinery.
- Config stubs keep non-tracking builds link-safe without sprinkling `#ifdef`s through call sites.

## Risks
- Ordering in `kvm_page_track_write()` is part of the contract; changing it could alter observer behavior.
- Callers relying on external tracking must tolerate the build-time stubs when `CONFIG_KVM_EXTERNAL_WRITE_TRACKING` is off.

## Test/build signals
- The header’s primary build signal is the `CONFIG_KVM_EXTERNAL_WRITE_TRACKING` split between full declarations and inline stubs.
- Minimal inline bodies make dead-code elimination and call-site coverage straightforward in non-tracking builds.
