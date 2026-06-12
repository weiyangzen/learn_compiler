# Research: sources/linux/arch/x86/kvm/mmu.h

## Purpose

`mmu.h` is the shared KVM x86 MMU contract header. It defines paging-bit constants, MMU role masks, inline translation and permission helpers, and the public function declarations used by the rest of KVM x86 to initialize, load, reload, synchronize, and query shadow/TDP MMU state. The file is not an implementation unit; its main job is to centralize MMU semantics and fast-path helpers that must be visible across the x86 KVM codebase.

## Important APIs/Data Structures

- The header defines the architectural paging bit masks KVM uses when inspecting or synthesizing guest paging structures: `PT_PRESENT_MASK`, `PT_WRITABLE_MASK`, `PT_USER_MASK`, cacheability bits, accessed/dirty bits, page-size bits, PAT bits, global bits, and `PT64_NX_MASK`.
- Root-level constants (`PT64_ROOT_5LEVEL`, `PT64_ROOT_4LEVEL`, `PT32_ROOT_LEVEL`, `PT32E_ROOT_LEVEL`) expose the paging depth model the KVM MMU code expects to support.
- MMU role masks (`KVM_MMU_CR4_ROLE_BITS`, `KVM_MMU_CR0_ROLE_BITS`, `KVM_MMU_EFER_ROLE_BITS`) define which guest control bits materially change MMU behavior and therefore influence MMU role selection and cached metadata.
- Core external APIs declared here include:
  - initialization/setup: `kvm_init_mmu()`, `kvm_init_shadow_npt_mmu()`, `kvm_init_shadow_ept_mmu()`, `kvm_mmu_post_init_vm()`, `kvm_mmu_pre_destroy_vm()`;
  - runtime entry points: `kvm_mmu_load()`, `kvm_mmu_unload()`, `kvm_mmu_free_obsolete_roots()`, `kvm_mmu_sync_roots()`, `kvm_mmu_sync_prev_roots()`, `kvm_handle_page_fault()`, `kvm_can_do_async_pf()`, `kvm_mmu_track_write()`;
  - configuration hooks: `kvm_mmu_set_mmio_spte_mask()`, `kvm_mmu_set_mmio_spte_value()`, `kvm_mmu_set_me_spte_mask()`, `kvm_mmu_set_ept_masks()`, `kvm_mmu_get_max_tdp_level()`, `kvm_tdp_mmu_map_private_pfn()`.
- Inline helpers provide most of the interesting local semantics:
  - `rsvd_bits()` constructs reserved-bit masks for page-table validation logic;
  - `kvm_mmu_max_gfn()` computes the maximum guest frame number KVM should ever map, keyed off host `MAXPHYADDR` when TDP is enabled;
  - `kvm_mmu_reload()` is the fast path for reusing an existing root or reloading when `root.hpa` is invalid;
  - `kvm_get_pcid()`, `kvm_get_active_pcid()`, and `kvm_get_active_cr3_lam_bits()` extract CR3-derived tagging state;
  - `kvm_mmu_load_pgd()` pushes the current MMU root into the architecture backend;
  - `kvm_mmu_refresh_passthrough_bits()` and `permission_fault()` encode permission-check semantics, including CR0.WP passthrough refresh, SMAP/AC handling, and PKRU-based faults;
  - `kvm_shadow_root_allocated()`, `kvm_memslots_have_rmaps()`, `kvm_translate_gpa()`, `kvm_has_mirrored_tdp()`, `kvm_gfn_direct_bits()`, `kvm_is_addr_direct()`, and `kvm_is_gfn_alias()` expose storage model and nested-translation helpers;
  - slot/page accounting helpers (`gfn_to_index()`, `__kvm_mmu_slot_lpages()`, `kvm_mmu_slot_lpages()`, `kvm_update_page_stats()`) support large-page and statistics accounting.

## Control Flow

- The header suggests a standard MMU runtime lifecycle:
  - initialize an MMU flavor for the vCPU (`kvm_init_mmu()` or nested/EPT/NPT-specific initializers);
  - load roots on demand (`kvm_mmu_load()` or `kvm_mmu_reload()`);
  - handle faults and writes (`kvm_handle_page_fault()`, `kvm_mmu_track_write()`);
  - synchronize or recycle roots as requests accumulate (`kvm_mmu_sync_roots()`, `kvm_mmu_free_obsolete_roots()`);
  - unload or destroy on teardown.
- `kvm_mmu_reload()` captures the key fast-path decision. It first honors the `KVM_REQ_MMU_FREE_OBSOLETE_ROOTS` request and then reuses the current MMU root whenever `root.hpa` is valid; only missing roots force a full `kvm_mmu_load()`.
- `permission_fault()` is the most detailed inline control path in the file:
  - it normalizes the page-fault error-code view of the access;
  - derives whether SMAP checks are effectively disabled via `EFLAGS.AC` and access type;
  - refreshes passthrough permission bits for TDP MMUs when necessary;
  - indexes a precomputed permission table in `mmu->permissions`;
  - optionally layers PKRU checks on top and synthesizes the final page-fault error code.
- `kvm_translate_gpa()` shows the nested-translation split explicitly: most MMUs treat the GPA as final, while the nested walker delegates to `translate_nested_gpa()`.

## Dependencies

- The file depends on `linux/kvm_host.h` for the core VM/vCPU/MMU structures and KVM request/stat helpers.
- It includes local x86 KVM headers `kvm_cache_regs.h`, `x86.h`, and `cpuid.h`, which signals that MMU helpers depend on cached control-register state, x86 fault/access definitions, and guest CPU feature checks.
- Many helpers assume architecture globals or backend hooks exist elsewhere, for example `tdp_enabled`, `kvm_host.maxphyaddr`, `kvm_x86_call(load_mmu_pgd)`, and `translate_nested_gpa()`.
- The permission path depends on page-fault bit definitions, CR3/CR4 feature bits, PKRU state in `vcpu->arch.pkru`, and permission tables precomputed in `struct kvm_mmu`.

## Integration Points

- This header is the seam between common x86 KVM code and the actual MMU implementations. Callers elsewhere can perform permission checks, root loading, nested GPA translation, and large-page accounting without knowing the full implementation details.
- The TDP-vs-shadow split is visible throughout: `kvm_mmu_max_gfn()`, `kvm_mmu_refresh_passthrough_bits()`, `kvm_memslots_have_rmaps()`, and `kvm_has_mirrored_tdp()` all steer behavior based on whether KVM is using TDP MMU, shadow roots, or mirrored-TDP configurations such as TDX.
- Nested virtualization integrates through the explicit nested initializers and through `kvm_translate_gpa()`, which treats `vcpu->arch.nested_mmu` as a special walker.
- Memory-slot accounting and page-stat helpers integrate the MMU layer with per-VM statistics and with large-page tracking across memslots.

## Risks

- `kvm_mmu_max_gfn()` deliberately keys off host physical address width under TDP. That is a simplifying assumption with important correctness consequences; any mismatch between host-visible and effective hardware limits changes what guest GPAs KVM will ever map.
- `permission_fault()` packs a large amount of architecture policy into a compact inline function. The indexing scheme using PFEC bits, SMAP state, PKRU masks, and precomputed permission tables is efficient but easy to misuse or break if adjacent definitions change.
- The passthrough-refresh logic explicitly exempts some MMU flavors and refreshes others lazily. If a caller assumes MMU metadata is always current without going through this helper, stale permission decisions are possible.
- Several helpers expose concurrency-sensitive state, especially `kvm_shadow_root_allocated()` with acquire semantics and `kvm_mmu_reload()` with request consumption. Reimplementing those checks elsewhere would risk memory-ordering bugs.

## Test/Build Signals

- The header has good build-time signaling: strong include guards, SPDX metadata, `BUILD_BUG_ON` use in `rsvd_bits()` and `kvm_get_pcid()`, and `#ifdef CONFIG_X86_64` handling for `tdp_mmu_enabled`.
- The inline helpers include explicit comments explaining architectural assumptions, especially around host `MAXPHYADDR`, CR0.WP passthrough, mirrored roots, and shadow-root publication ordering. That is a good maintainability signal because these are non-obvious invariants.
- There are no direct tests in the file. Validation is indirect through any KVM x86 build/runtime path that exercises page-fault handling, TDP/shadow MMU switching, nested translation, PKRU/SMAP permission enforcement, or memslot/root synchronization behavior.
