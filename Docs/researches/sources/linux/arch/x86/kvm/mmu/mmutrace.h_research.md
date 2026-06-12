# Research: sources/linux/arch/x86/kvm/mmu/mmutrace.h

## Purpose
Tracepoint definition header for the x86 KVM MMU subsystem. It declares the structured events used to observe MMU page walks, SPTE mutations, MMIO SPTE handling, fast page-fault outcomes, shadow-page lifecycle changes, TDP SPTE updates, and huge-page splitting.

## Important APIs/Data Structures
- Reusable event field macros:
  `KVM_MMU_PAGE_FIELDS`, `KVM_MMU_PAGE_ASSIGN()`, and `KVM_MMU_PAGE_PRINTK()` capture and format the common `struct kvm_mmu_page` identity fields used across several events.
- `kvm_mmu_trace_pferr_flags`: shared flag table for decoding page-fault error bits such as present, write, user, reserved, fetch, PK, SS, and SGX.
- `TRACE_DEFINE_ENUM()` exports `RET_PF_CONTINUE`, `RET_PF_RETRY`, `RET_PF_EMULATE`, `RET_PF_WRITE_PROTECTED`, `RET_PF_INVALID`, `RET_PF_FIXED`, and `RET_PF_SPURIOUS` so trace consumers can interpret MMU page-fault returns.
- Event classes:
  `kvm_mmu_set_bit_class` factors the common GPA computation for accessed/dirty-bit update events, and `kvm_mmu_page_class` factors the common shadow-page metadata for sync/unsync/zap events.
- Key trace events include `kvm_mmu_pagetable_walk`, `kvm_mmu_paging_element`, `kvm_mmu_walker_error`, `kvm_mmu_get_page`, `mark_mmio_spte`, `handle_mmio_page_fault`, `fast_page_fault`, `kvm_mmu_zap_all_fast`, `check_mmio_spte`, `kvm_mmu_set_spte`, `kvm_mmu_spte_requested`, `kvm_tdp_mmu_spte_changed`, and `kvm_mmu_split_huge_page`.

## Control Flow
This file is declarative, but it closely follows runtime MMU control flow. A page-table walk starts with `kvm_mmu_pagetable_walk`, records intermediate entries with `kvm_mmu_paging_element`, and can terminate in `kvm_mmu_walker_error`. Shadow-page allocation and reuse are reported through `kvm_mmu_get_page`, while later synchronization or invalidation emits `kvm_mmu_sync_page`, `kvm_mmu_unsync_page`, and `kvm_mmu_prepare_zap_page`.

Page-fault handling is instrumented at several decision points. MMIO faults emit `mark_mmio_spte`, `check_mmio_spte`, and `handle_mmio_page_fault`. Normal mapping work emits `kvm_mmu_spte_requested` before a mapping is created and `kvm_mmu_set_spte` once a leaf SPTE is installed. Lockless repair attempts report through `fast_page_fault`, including both the old and new SPTE values and whether the result was spurious or fixed.

Large structural operations have their own signals. Global invalidation emits `kvm_mmu_zap_all_fast`, TDP leaf or non-leaf SPTE mutations emit `kvm_tdp_mmu_spte_changed`, and huge-page demotion emits `kvm_mmu_split_huge_page`.

## Dependencies
- Uses the kernel tracepoint infrastructure from `<linux/tracepoint.h>` and `<linux/trace_events.h>`.
- Depends on KVM MMU types and helpers being visible at inclusion time, including `struct kvm_mmu_page`, `struct kvm_page_fault`, `union kvm_mmu_page_role`, permission bits, and MMIO-generation helpers.
- Included from `mmu.c` with `CREATE_TRACE_POINTS` to instantiate the actual trace definitions.

## Integration Points
- Provides the observability contract consumed by ftrace/perf/tracefs users investigating KVM MMU behavior.
- Couples directly to `mmu.c`, which calls the generated `trace_*` helpers on fault, mapping, zap, and MMIO paths.
- Ties userspace trace interpretation to internal MMU return codes through the exported `RET_PF_*` enums.
- Uses `TRACE_INCLUDE_PATH mmu` and `TRACE_INCLUDE_FILE mmutrace` so the generated trace code resolves back into the local KVM MMU directory layout.

## Risks
- Event layouts are effectively a tracing ABI for tooling. Renaming fields, changing enum coverage, or altering print semantics can break analysis scripts even when the kernel still builds.
- `KVM_MMU_PAGE_PRINTK()` reconstructs role information from packed bits; if role encoding changes without updating this formatter, traces become misleading rather than obviously broken.
- Because tracing is often used for race investigation, missing an event at a key transition can hide the real bug and send debugging effort in the wrong direction.
- Some event fields derive permissions or access flags from architecture-specific masks. If those masks change, stale trace formatting can misreport the effective SPTE state.

## Test/Build Signals
- Build signals come from the tracepoint generation pipeline itself: malformed field definitions, missing types, or enum drift will fail compilation when `mmu.c` includes this header with `CREATE_TRACE_POINTS`.
- Runtime signals show up in `tracefs` or perf/ftrace captures, giving direct evidence for page-walk sequences, SPTE installs, fast-fault success rates, MMIO generation mismatches, and huge-page split activity.
- Debugging quality depends on keeping `TRACE_DEFINE_ENUM()` synchronized with the internal `RET_PF_*` list documented in `mmu_internal.h`; desynchronization is a concrete maintenance hazard.
