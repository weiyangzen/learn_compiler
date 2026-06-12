# Research: sources/linux/arch/x86/kvm/debugfs.c

## Purpose

This file exposes x86-specific KVM runtime state through `debugfs`. It provides lightweight read-only vCPU observability for timer, guest-mode, and TSC state, plus a VM-level MMU reverse-map histogram that helps inspect shadow/TDP mapping pressure.

## Important APIs/data structures

- `vcpu_get_timer_advance_ns()`, `vcpu_get_guest_mode()`, `vcpu_get_tsc_offset()`, `vcpu_get_tsc_scaling_ratio()`, and `vcpu_get_tsc_scaling_frac_bits()`: simple getters wrapped by `DEFINE_SIMPLE_ATTRIBUTE(...)`.
- `kvm_arch_create_vcpu_debugfs()`: x86 hook that creates per-vCPU debugfs files such as `guest_mode`, `tsc-offset`, `lapic_timer_advance_ns`, and TSC scaling fields.
- `RMAP_LOG_SIZE` and `kvm_lpage_str[]`: constants for summarizing reverse-map occupancy across 4K, 2M, and 1G page sizes.
- `kvm_mmu_rmaps_stat_show()`: the VM-level seqfile producer that walks memslots and buckets reverse-map counts.
- `kvm_mmu_rmaps_stat_open()`, `kvm_mmu_rmaps_stat_release()`, and `mmu_rmaps_stat_fops`: seqfile plumbing for safe KVM lifetime handling.
- `kvm_arch_create_vm_debugfs()`: x86 hook that creates `mmu_rmaps_stat` under the VM debugfs directory.

## Control flow

- Per-vCPU file creation is straightforward: `kvm_arch_create_vcpu_debugfs()` unconditionally creates `guest_mode` and `tsc-offset`, conditionally exposes LAPIC timer advance data when an in-kernel LAPIC exists, and conditionally exposes TSC scaling details when hardware TSC control is available.
- VM-level MMU reporting begins when userspace opens `mmu_rmaps_stat`. `kvm_mmu_rmaps_stat_open()` first acquires a safe KVM reference with `kvm_get_kvm_safe()`, then attaches the VM pointer to a seqfile session.
- On read, `kvm_mmu_rmaps_stat_show()` allocates per-page-size histograms, acquires `slots_lock` and `mmu_lock`, walks every memslot address-space ID, and counts the number of SPTE references in each reverse-map head by using `pte_list_count()` and bucketing the result with `ffs(...)`.
- After traversal it drops locks, prints a header describing the bucket ranges, then emits one line per page size before freeing temporary memory.
- Closing the file runs `kvm_mmu_rmaps_stat_release()`, which drops the KVM reference and releases the seqfile.

## Dependencies

- It depends on `<linux/kvm_host.h>` and `<linux/debugfs.h>` for KVM core state and debugfs interfaces.
- Internal KVM x86 dependencies include `lapic.h`, `mmu.h`, and `mmu/mmu_internal.h`.
- The rmap histogram relies on MMU helpers and data structures such as `struct kvm_rmap_head`, `struct kvm_memory_slot`, `struct kvm_memslots`, `kvm_mmu_slot_lpages()`, and `pte_list_count()`.

## Integration points

- The generic KVM debugfs setup calls `kvm_arch_create_vcpu_debugfs()` and `kvm_arch_create_vm_debugfs()` to attach x86-specific files.
- LAPIC state is surfaced through the per-vCPU timer advance file, so APIC timing diagnostics depend on this path.
- MMU developers and operators can use `mmu_rmaps_stat` to inspect reverse-map fanout, which is relevant when diagnosing aging, recycling, or mapping explosion issues.
- TSC virtualization state is exposed directly from vCPU architecture fields, making this file a thin observability layer over timing-related subsystems.

## Risks

- The MMU rmap walk takes `slots_lock` and `mmu_lock` while scanning every memslot and every large-page rmap bucket. On large guests this is intentionally diagnostic, not cheap.
- Histogram bucketing assumes `RMAP_LOG_SIZE` is large enough for expected fanout and clamps unexpected values with `WARN_ON_ONCE(...)`, which means pathological mapping counts degrade observability precision.
- The vCPU debugfs getters dereference architecture state directly. They are safe for diagnostics, but they are not synchronization-heavy or intended as a stable userspace ABI.
- `mmu_rmaps_stat_open()` must pair the KVM reference correctly with release; otherwise debugfs lifetime races would be possible. The explicit `kvm_get_kvm_safe()` / `kvm_put_kvm()` pairing is the safeguard.

## Test/build signals

- The file is conditionally informative rather than feature-critical: it gates output on runtime capabilities such as `lapic_in_kernel(vcpu)`, `kvm_caps.has_tsc_control`, and `kvm_memslots_have_rmaps(kvm)`.
- The seqfile/open/release pattern and explicit reference counting are strong signals that the code is expected to be exercised under concurrent teardown/debug scenarios.
- There are no tests in the file and no exported symbols; the main validation signals are lock usage, `WARN_ON_ONCE(...)`, and the fact that each debugfs node is read-only or diagnostic by construction.
