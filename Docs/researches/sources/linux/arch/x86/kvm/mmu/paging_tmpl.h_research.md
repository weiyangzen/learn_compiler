# Research: sources/linux/arch/x86/kvm/mmu/paging_tmpl.h

## Purpose
`paging_tmpl.h` is the template that generates KVM’s legacy/shadow MMU walkers and fault handlers for 32-bit paging, 64-bit paging, and nested EPT walks. It translates guest page tables into shadow page tables, handles accessed/dirty propagation, prefetch, synchronization, and final shadow SPTE installation.

## Important APIs/data structures
- Template-time aliases such as `FNAME(...)`, `pt_element_t`, and per-PTTYPE constants specialize the code for 32-bit, 64-bit, and EPT guest page tables.
- `struct guest_walker` records the in-progress guest page-table walk: levels, gPTEs, GPAs, user pointers, per-level access, final GFN, and fault state.
- Core helpers include `FNAME(gpte_access)`, `FNAME(is_present_gpte)`, `FNAME(is_rsvd_bits_set)`, `FNAME(update_accessed_dirty_bits)`, `FNAME(gpte_changed)`, and `FNAME(pte_prefetch)`.
- Main control entry points are `FNAME(walk_addr_generic)`, `FNAME(fetch)`, `FNAME(page_fault)`, `FNAME(gva_to_gpa)`, `FNAME(get_level1_sp_gpa)`, and `FNAME(sync_spte)`.

## Control flow
- `FNAME(page_fault)()` drives the legacy MMU fault path. It walks guest page tables, handles guest page faults vs. shadow faults, respects page tracking, tops up caches, faults in the host PFN, then takes `mmu_lock` and builds/fixes shadow mappings.
- `FNAME(walk_addr_generic)()` emulates hardware page walking: fetch each guest paging entry, translate guest table accesses through nested GPA translation, validate present/reserved bits, aggregate permissions, update guest accessed/dirty bits when needed, and either return the translated GFN or synthesize a guest fault.
- `FNAME(fetch)()` validates that observed guest PTEs are still current, reuses or creates shadow child pages, synchronizes unsync children, adjusts huge-page eligibility, and installs the terminal shadow SPTE via `mmu_set_spte()`.
- `FNAME(sync_spte)()` re-reads a guest PTE for an unsync shadow page entry, drops the SPTE if the guest mapping disappeared/changed, or rebuilds permissions in place if only protections changed.
- Prefetch helpers opportunistically populate adjacent SPTEs from nearby guest PTEs, but avoid doing so while invalidation is in progress.

## Dependencies
- Depends on MMU infrastructure provided by surrounding source files: `mmu_set_spte()`, `link_shadow_page()`, `kvm_mmu_get_child_sp()`, `kvm_mmu_faultin_pfn()`, `page_fault_handle_page_track()`, `sync_mmio_spte()`, and many tracing helpers.
- Uses x86 permission logic (`permission_fault()`, CR0.WP, SMEP, NX, PKE), nested GPA translation, and guest memory access primitives.
- Shares SPTE semantics with `spte.h`/`spte.c`, especially for present bits, MMIO SPTEs, access-tracking, and dirty logging.

## Integration points
- Included multiple times by the MMU implementation to generate concrete functions like `paging64_page_fault()` and EPT-specific walkers.
- Sits between guest-visible page-table semantics and KVM’s internal shadow MMU/SPTE layer.
- Feeds into page tracking, MMIO emulation, dirty logging, huge-page policy, and nested translation behavior.

## Risks
- The template is dense and highly coupled to compile-time PTTYPE settings; subtle changes can regress only one paging mode.
- Correctness depends on revalidating guest PTEs after taking `mmu_lock`; missing a `gpte_changed()` check would race concurrent guest updates.
- EPT handling overloads access-bit meanings (`ACC_USER_MASK` as readability), increasing the chance of permission bugs.
- Accessed/dirty update paths must respect read-only memslots and nested translation semantics; mistakes can corrupt guest page tables or lose A/D state.

## Test/build signals
- Compile-time specialization is enforced through `#if PTTYPE` branches and `#undef` cleanup at the end of the file.
- Many paths have `WARN_ON_ONCE`, `BUG_ON`, and explicit fault synthesis for invariant violations.
- Tracing hooks such as `trace_kvm_mmu_pagetable_walk`, `trace_kvm_mmu_set_accessed_bit`, and `trace_kvm_mmu_walker_error` provide runtime observability.
