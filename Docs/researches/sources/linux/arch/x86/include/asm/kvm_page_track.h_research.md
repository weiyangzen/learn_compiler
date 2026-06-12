# Research: sources/linux/arch/x86/include/asm/kvm_page_track.h

## Purpose
Defines the optional external write-tracking notifier interface for x86 KVM guest memory. It lets other KVM subsystems register callbacks that observe writes to tracked guest frames and memslot removal events.

## Important APIs/Data Structures
- `struct kvm_page_track_notifier_head` stores the SRCU domain and notifier list used to protect callback readers.
- `struct kvm_page_track_notifier_node` carries the `track_write` and `track_remove_region` callbacks for a consumer.
- `kvm_page_track_register_notifier()`, `kvm_page_track_unregister_notifier()`, `kvm_write_track_add_gfn()`, and `kvm_write_track_remove_gfn()` are the externally visible registration and tracking hooks.

## Control Flow
- When `CONFIG_KVM_EXTERNAL_WRITE_TRACKING` is enabled, KVM keeps notifier nodes in an hlist and uses SRCU for safe callback traversal.
- A guest write to a tracked page eventually triggers `track_write()` after write emulation has completed, so observers see the written bytes rather than only the fault.
- Memslot teardown paths trigger `track_remove_region()` so consumers can drop metadata before the guest frame range disappears.

## Dependencies
- Depends on `linux/kvm_types.h` for `gfn_t`, `gpa_t`, and `struct kvm` visibility.
- The comments explicitly tie write-side locking to `kvm->mmu_lock` and read-side lifetime to `track_srcu`.

## Integration Points
- Integrates with the x86 KVM MMU and memslot code, which call the add/remove and notify paths when guest page tracking is active.
- Provides an out-of-line hook for subsystems such as dirty logging or debug-style page observers without hardwiring those users into the MMU implementation.

## Risks
- Callback users need to respect the locking model documented in the header or they can race with memslot teardown and MMU updates.
- The interface only exists when `CONFIG_KVM_EXTERNAL_WRITE_TRACKING` is on; otherwise only an empty placeholder node type is available.

## Test/Build Signals
- The primary build signal is `CONFIG_KVM_EXTERNAL_WRITE_TRACKING`; with it off, the file intentionally compiles to a minimal stub interface.
- The empty notifier-node fallback is a compile convenience that lets test or direct-inclusion builds keep structure definitions stable even when tracking support is disabled.
