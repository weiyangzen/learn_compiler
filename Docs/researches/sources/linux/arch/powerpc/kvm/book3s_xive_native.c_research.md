# Research: sources/linux/arch/powerpc/kvm/book3s_xive_native.c

## Purpose
This file implements the KVM native XIVE device mode, where userspace configures guest interrupt presenters, sources, and event queues through native XIVE KVM device attributes and MMIO mappings rather than through XICS compatibility interfaces. It builds on the common XIVE core to expose queue/source configuration, ESB/TIMA mmap support, reset/sync operations, VP state access, and native device lifecycle.

## Important APIs/data structures
- vCPU lifecycle helpers: `kvmppc_xive_native_connect_vcpu()`, `kvmppc_xive_native_cleanup_vcpu()`, and `kvmppc_xive_native_cleanup_queue()`.
- mmap/page-fault handlers: `kvmppc_xive_native_mmap()`, `xive_native_esb_fault()`, and `xive_native_tima_fault()`.
- Source configuration APIs: `kvmppc_xive_native_set_source()`, `kvmppc_xive_native_set_source_config()`, `kvmppc_xive_native_update_source_config()`, and `kvmppc_xive_native_sync_source()`.
- Queue configuration APIs: `kvmppc_xive_native_set_queue_config()` and `kvmppc_xive_native_get_queue_config()`.
- Control helpers: `kvmppc_xive_reset()`, `kvmppc_xive_native_eq_sync()`, and `kvmppc_xive_native_get_vp()/set_vp()`.
- Device attr and lifecycle hooks: `kvmppc_xive_native_set_attr()`, `get_attr()`, `has_attr()`, `kvmppc_xive_native_create()`, `kvmppc_xive_native_release()`, and `kvm_xive_native_ops`.
- It reuses common XIVE structures and cleanup helpers from `book3s_xive.h` and `book3s_xive.c`.

## Control flow
- Device creation allocates/reinitializes a shared `kvmppc_xive` object, sets native ops and locks, and publishes the device through `kvm->arch.xive`.
- vCPU connection allocates/validates a VP, enables it in OPAL, installs queue placeholders, and marks the vCPU as using native XIVE interrupts.
- Userspace can `mmap()` TIMA and ESB regions; accesses fault into `xive_native_tima_fault()` or `xive_native_esb_fault()`, which validate offsets and insert the corresponding PFN for the guest-visible pages.
- Source creation allocates an emulated IPI backing IRQ if necessary, restores LSI state from userspace configuration, masks the source initially, and marks it valid.
- Source-config updates parse packed userspace fields, validate priority, choose a target VP if needed, and reprogram the active backing interrupt routing and EISN.
- Queue-config updates validate queue size/alignment, pin the guest backing page, configure the queue in OPAL, optionally restore queue state, and attach escalation interrupts.
- Reset/sync controls tear down queue attachments and routing state or force OPAL/source/queue synchronization while marking guest queue pages dirty for migration.
- Device release clears outstanding mappings, mutex-excludes vCPU state updates, cleans up all vCPU presenters and sources, and returns the reusable `kvmppc_xive` storage to the VM cache.

## Dependencies
- Depends on OPAL/native XIVE support for VP, IRQ, queue, and state operations.
- Uses generic KVM device mmap infrastructure, page pinning and GFN translation, SRCU-protected memory-slot lookup, and dirty-page marking.
- Reuses shared routing, source cleanup, and debug helpers from the common XIVE implementation.

## Integration points
- Common XIVE core in `book3s_xive.c` supplies data structures, target-selection helpers, source cleanup, queue debug dumping, and reusable device-object allocation.
- Userspace-facing KVM native XIVE APIs map directly into this file’s attr groups for sources, source config, queue config, queue sync, and reset.
- Guest entry/exit code observes the same `vcpu->arch.xive_*` saved state and escalation fields as in compatibility mode.

## Risks
- The mmap fault handlers expose hardware pages directly; offset validation and mapping invalidation (`reset_mapped`) are critical to avoid stale or incorrect guest mappings.
- Queue configuration relies on guest GPA alignment, host page-size compatibility, and long-lived page references; failures or missing cleanup can leak pages or break migration state.
- Reset and sync operations modify live routing and queue state under mixed locking (mutex plus source-block spinlocks), so ordering bugs could leave sources half-detached.
- Native mode inherits subtle PQ and EOI semantics from the common layer while exposing more of them to userspace, increasing the risk of guest/userspace configuration mismatches.

## Test/build signals
- Build signals include successful linkage against native XIVE/OPAL helpers and KVM device mmap support.
- Runtime signals include successful source/queue configuration from userspace, correct ESB/TIMA mmaps, correct VP state save/restore, and reliable reset/eq-sync behavior.
- Migration-oriented queue dirtying and queue-state restore are good signal surfaces because they exercise both memory mapping and OPAL queue-state APIs.
