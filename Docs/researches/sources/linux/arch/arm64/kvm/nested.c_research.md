# Research: sources/linux/arch/arm64/kvm/nested.c

## Purpose
This file is the core of arm64 KVM nested virtualization support. It manages shadow stage-2 MMU contexts for guest hypervisors, walks guest stage-2 tables to forward faults correctly, tracks and invalidates cached VNCR_EL2 translations, constrains visible ID/sysreg state for nested guests, and handles nested-specific run-loop requests and hardware-state synchronization.

## Important APIs/data structures
- Shadow MMU lifecycle: `kvm_init_nested()`, `kvm_vcpu_init_nested()`, `lookup_s2_mmu()`, `get_s2_mmu_nested()`, `kvm_vcpu_load_hw_mmu()`, `kvm_vcpu_put_hw_mmu()`, `kvm_arch_flush_shadow_all()`.
- Guest stage-2 walk path: `kvm_walk_nested_s2()`, `walk_nested_s2_pgd()`, `struct s2_walk_info`, `struct kvm_s2_trans`.
- TLB invalidation helpers: `compute_tlb_inval_range()`, `kvm_s2_mmu_iterate_by_vmid()`, `kvm_handle_s1e2_tlbi()`, `kvm_nested_s2_wp()`, `kvm_nested_s2_unmap()`, `kvm_nested_s2_flush()`.
- VNCR translation cache: `struct vncr_tlb`, `kvm_vcpu_allocate_vncr_tlb()`, `kvm_translate_vncr()`, `kvm_handle_vncr_abort()`, `kvm_map_l1_vncr()`.
- Nested feature/sysreg sanitization: `limit_nv_id_reg()`, `kvm_init_nv_sysregs()`, `kvm_vcpu_apply_reg_masks()`.
- Nested run-loop and state hooks: `check_nested_vcpu_requests()`, `kvm_nested_flush_hwstate()`, `kvm_nested_sync_hwstate()`, `kvm_nested_setup_mdcr_el2()`.

## Control flow
- VM setup begins in `kvm_init_nested()`, which clears shadow-MMU state. Per-vCPU setup in `kvm_vcpu_init_nested()` allocates a VNCR backing page and expands the VM's pool of reusable shadow `kvm_s2_mmu` contexts based on online vCPU count.
- When running a nested guest, `kvm_vcpu_load_hw_mmu()` either reuses a retained shadow MMU or allocates one via `get_s2_mmu_nested()`. Matching prefers exact `VTTBR`/`VTCR` state when guest stage-2 is enabled, or VMID-only matches when it is disabled.
- Fault forwarding uses `kvm_walk_nested_s2()`, which derives walk parameters from guest `VTCR_EL2`, reads guest stage-2 descriptors from guest memory, optionally sets access flags, and returns either a translated output address or a synthesized ESR fault status.
- Permission faults may be re-injected to the guest hypervisor by `kvm_s2_handle_perm_fault()`, while `kvm_inject_s2_fault()` writes `FAR_EL2`/`HPFAR_EL2` and injects a nested synchronous exception.
- VNCR aborts follow a separate path: a translation fault triggers `kvm_translate_vncr()`, which walks guest EL2 stage-1, faults in the target page, caches the translation in `struct vncr_tlb`, and requests `KVM_REQ_MAP_L1_VNCR_EL2`. Later, `kvm_map_l1_vncr()` installs a per-CPU fixmap mapping if permissions and ASID still match.
- TLBI and MMU-notifier style invalidations scan either shadow MMUs or per-vCPU VNCR caches, invalidating cached entries and clearing fixmaps as required.
- Nested run-loop requests are drained in `check_nested_vcpu_requests()`: complete pending shadow-MMU unmaps, map VNCR pages, and inject guest-hypervisor IRQs.
- Sysreg sanitization is initialized once per VM in `kvm_init_nv_sysregs()`, which computes RES0/RES1 masks for nested-visible EL2 sysregs after ID register limiting in `limit_nv_id_reg()`.

## Dependencies
- KVM MMU and pgtable infrastructure, including stage-2 init/free/unmap/flush helpers and page-table leaf lookups.
- Arm sysreg definitions and nested virtualization feature helpers from `<asm/kvm_nested.h>` and related headers.
- KVM guest-memory APIs for reading guest stage-2 descriptors and faulting in VNCR backing pages.
- Debugfs nested shadow-MMU dump support from [ptdump.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/ptdump.c).
- KVM request, lock, SRCU, and fault-invalidation sequencing primitives.

## Integration points
- Central to every nested-virtualization path on arm64: stage-2 fault handling, nested sysreg exposure, vCPU load/put, PMU/debug trap configuration, and nested interrupt/SError delivery.
- Coordinates with [reset.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/reset.c) for VNCR allocation teardown and PA-size limits.
- Uses [pmu-emul.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/pmu-emul.c) assumptions when setting up nested MDCR/PMU behavior.
- Creates and removes nested stage-2 debugfs files through [ptdump.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/ptdump.c).

## Risks
- Shadow-MMU reuse is performance-driven and keyed by guest-controlled EL2 state; subtle mismatches in `VTTBR`, `VTCR`, or VMID semantics would create stale translations.
- VNCR caching is intentionally approximate and relies on global locking plus invalidation scans to emulate architectural behavior that real hardware would get “for free”.
- Many architectural capabilities are deliberately limited or hidden in `limit_nv_id_reg()`. Any future nested feature enablement must update both ID exposure and masking logic.
- The file contains several explicit notes about architectural brokenness in FEAT_NV2 and compensating “slop”; these areas are fragile by design.
- There are multiple concurrency-sensitive paths involving `mmu_lock`, SRCU, per-CPU fixmaps, refcounts, and vCPU requests. Reordering can easily introduce use-after-free or stale-mapping bugs.

## Test/build signals
- Build signals include successful compilation against nested-virt, sysreg, MMU, and debugfs support.
- High-value runtime tests are nested stage-2 translation faults, permission-fault forwarding, VMID-based TLB invalidation, VNCR translation faults and remaps, guest TLBI coverage, and nested PMU/debug state transitions.
- Debugfs shadow-MMU dumps and warnings around unexpected MMU reuse or invalidation behavior provide useful diagnosis when nested guests misbehave.
