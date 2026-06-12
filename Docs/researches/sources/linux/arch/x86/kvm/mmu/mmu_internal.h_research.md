# Research: sources/linux/arch/x86/kvm/mmu/mmu_internal.h

## Purpose
Private internal header for the x86 KVM MMU implementation. It defines helper macros, invalid-root conventions, the core `struct kvm_mmu_page` shadow-page descriptor, `struct kvm_page_fault`, and internal function prototypes shared across `mmu.c` and neighboring MMU implementation files.

## Important APIs/Data Structures
- Page-table math macros: `__PT_BASE_ADDR_MASK`, `__PT_LEVEL_SHIFT()`, `__PT_INDEX()`, `__PT_LVL_ADDR_MASK()`, `__PT_LVL_OFFSET_MASK()`, `__PT_ENT_PER_PAGE()`. These encapsulate generic level/index computations for both guest and shadow page tables.
- PAE-root conventions: `INVALID_PAE_ROOT` and `IS_VALID_PAE_ROOT()` encode the special case where a zero PDPTR is the safe invalid marker instead of `INVALID_PAGE`.
- `typedef u64 __rcu *tdp_ptep_t`: typed TDP page-table pointer used for RCU-protected TDP traversal and teardown.
- `struct kvm_mmu_page`: central shadow/TDP page descriptor containing list and hash links, role/gfn identity, SPTE array pointer, shadowed-translation metadata, root references, rmap linkage, unsync state, NX huge-page tracking, and async-free support.
- Inline helpers around `struct kvm_mmu_page`: `kvm_mmu_role_as_id()`, `kvm_mmu_page_as_id()`, `is_mirror_sp()`, `kvm_mmu_alloc_external_spt()`, `kvm_gfn_root_bits()`, `kvm_mmu_page_ad_need_write_protect()`, `gfn_round_for_level()`, `kvm_flush_remote_tlbs_gfn()`.
- `struct kvm_page_fault`: normalized per-fault state object carrying raw address/error-code inputs, decoded access flags, TDP/private/NX policy flags, chosen huge-page levels, memslot/GFN/PFN resolution, sequencing data for invalidation races, and special handling flags like `write_fault_to_shadow_pgtable`.
- Prototypes for shared operations such as `mmu_try_to_unsync_pages()`, `kvm_mmu_gfn_disallow_lpage()`, `kvm_mmu_slot_gfn_write_protect()`, `kvm_tdp_page_fault()`, `kvm_mmu_max_mapping_level()`, and NX huge-page tracking helpers.

## Control Flow
This header does not execute code directly, but it shapes the control flow of the MMU implementation by standardizing the objects passed between stages. `struct kvm_page_fault` is the most important example: `kvm_mmu_do_page_fault()` fills it from architectural fault inputs, mapping code updates its `max_level`, `req_level`, `goal_level`, `gfn`, and PFN fields, and the chosen backend returns one of the `RET_PF_*` outcomes declared here.

`struct kvm_mmu_page` similarly governs lifecycle flow. Allocation code fills its role/GFN identity and page-table pointers, mapping code attaches rmaps and parent links, sync/zap code uses unsync bits and root counts, and teardown paths consult flags like `tdp_mmu_page`, `tdp_mmu_scheduled_root_to_zap`, and `nx_huge_page_disallowed`.

The header also establishes important branching rules. Helpers such as `is_mirror_sp()` and `kvm_gfn_root_bits()` keep TDX mirrored/shared roots distinct. `kvm_mmu_page_ad_need_write_protect()` changes dirty-logging behavior for guest-mode pages. `gfn_round_for_level()` and `kvm_flush_remote_tlbs_gfn()` force callers to align flush ranges to huge-page boundaries instead of flushing arbitrary single GFNs.

## Dependencies
- Pulls in kernel and KVM base types from `<linux/types.h>`, `<linux/kvm_host.h>`, and `<asm/kvm_host.h>`.
- Depends on the public-facing local MMU declarations in `mmu.h`.
- Assumes many external role/permission constants, memslot helpers, and cache allocators defined elsewhere in KVM/x86 MMU code.

## Integration Points
- Included by `mmu.c` and related x86 KVM MMU units as the private contract for shadow-page and page-fault state.
- Bridges generic KVM memory-slot/dirty-logging infrastructure with x86-specific MMU code through `kvm_memory_slot`, `gfn_t`, PFN, and remote-TLB helpers.
- Encodes TDX/private-memory hooks through mirror-SP handling and `external_spt` allocation semantics.
- Keeps tracepoint-visible return codes in sync with `mmutrace.h` by documenting that `RET_PF_*` additions must also be exported through trace enums.

## Risks
- `struct kvm_mmu_page` is densely overloaded: shadow MMU, TDP MMU, TDX mirrored roots, unsync tracking, and async free all share one layout. Misunderstanding which union member is valid in which mode is an easy source of corruption.
- The PAE invalid-root rule is subtle but architecturally required. Reusing generic invalid-page markers here would create guest-visible reserved-bit faults.
- `struct kvm_page_fault` mixes immutable inputs and mutable derived state; callers that fail to maintain those fields consistently can make wrong huge-page or retry decisions.
- Several helpers quietly encode invariants with no runtime enforcement in non-debug builds, so misuse may compile cleanly and fail only under load.

## Test/Build Signals
- `KVM_MMU_WARN_ON()` becomes `WARN_ON_ONCE()` when `CONFIG_KVM_PROVE_MMU` is enabled, giving a debug-build signal path for internal invariant violations.
- Compile-time checking is implicit through shared struct and prototype usage: consumers will fail to build if fields, enums, or function signatures drift out of sync.
- Runtime validation signals appear indirectly through the code paths that consume these types, especially page-fault tracepoints, dirty-logging behavior, TLB flush alignment, and shadow-page zap/refcount assertions.
