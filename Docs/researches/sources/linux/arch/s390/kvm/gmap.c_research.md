# Research: sources/linux/arch/s390/kvm/gmap.c

## Purpose
`gmap.c` owns the lifecycle and mutation of s390 KVM guest address spaces. It creates and resizes guest ASCE roots, ages and unmaps mappings, links faulted host PFNs into guest translation trees, supports ucontrol address translation, manages storage-key enablement and secure-page teardown, and maintains VSIE shadow gmapped address spaces with reverse mappings.

## Important APIs/Data Structures
- Lifecycle: `gmap_new()`, `gmap_new_child()`, `gmap_remove_child()`, `gmap_dispose()`, `gmap_set_limit()`, `s390_replace_asce()`.
- Mapping maintenance: `gmap_age_gfn()`, `gmap_unmap_gfn_range()`, `gmap_sync_dirty_log()`, `gmap_try_fixup_minor()`, `gmap_link()`.
- Ucontrol support: `gmap_ucas_translate()`, `gmap_ucas_map()`, `gmap_ucas_unmap()`.
- Feature/state helpers: `gmap_split_huge_pages()`, `gmap_enable_skeys()`, `gmap_pv_destroy_range()`, `gmap_set_cmma_all_dirty()`.
- Shadowing/reverse maps: `gmap_insert_rmap()`, `gmap_protect_rmap()`, `_gmap_handle_vsie_unshadow_event()`, `gmap_create_shadow()`.

## Control Flow
- `gmap_new()` allocates the `struct gmap`, initializes list/radix-tree/lock state, allocates the top CRST, and constructs a valid ASCE with ownership flags.
- `gmap_set_limit()` converts a GFN limit into an ASCE table type and repeatedly calls `dat_set_asce_limit()` with MMU-cache retries.
- Aging and dirty-log sync walk the mapping tree with `dat.c` callbacks. They clear young or soft-dirty state, handle prefix-notification constraints, and mark backing folios dirty when necessary.
- `gmap_try_fixup_minor()` is the fast path for already-mapped faults. It walks to the leaf, upgrades young/dirty/protection bits in place, and invokes the fault callback if present.
- `gmap_link()` is the slow path that installs a new PTE or large-page CRSTE after `faultin.c` has resolved a host PFN; it chooses page-table level based on folio order and hugepage policy flags.
- Ucontrol translation stores parent-table metadata in page-table side fields and lazily creates child mappings as translation requests arrive.
- Shadow management protects parent mappings read-only, records reverse mappings in a radix tree, invalidates shadow state when parent mappings change, and either finds or builds a reusable shadow `gmap` for a given guest ASCE/EDAT level.

## Dependencies
- `dat.h` for all translation-table primitives and walkers.
- `faultin.h` for guest page pinning and invalidate-sequence retry helpers.
- KVM/uV helpers for secure-page conversion and protected-virtualization teardown.
- `asm/gmap_helpers.h` for auxiliary mapping operations such as COW-sharing disablement.

## Integration Points
- `faultin.c` calls `gmap_try_fixup_minor()` and `gmap_link()` for the core fault resolution path.
- `gaccess.c` relies on reverse mappings and shadow invalidation logic when servicing shadow DAT faults.
- Dirty logging, aging, CMMA, prefix refresh, and protected virtualization all meet here because the gmap is the shared software representation of guest mappings.
- Child gmapped structures are also how VSIE and ucontrol variants share or shadow the main guest address space.

## Risks
- The file mixes several lock domains: `mmu_lock`, `children_lock`, and `host_to_rmap_lock`, plus refcount/lifetime rules. Incorrect ordering would corrupt parent/child or shadow state.
- Prefix and VSIE notification bits make mapping updates observable outside this file; forgetting to clear or react to them can leave stale shadow or lowcore mappings active.
- Shadow creation and invalidation intentionally race with guest table updates, so the invalidate-sequence and retry logic is critical.
- Ucontrol mappings encode metadata in table side storage; misuse of those fields would break guest-to-host translation for that mode.

## Test/Build Signals
- The file is rich in runtime invariants: `KVM_BUG_ON()`, `lockdep_assert_held*()`, and refcount checks guard gmap lifetime and locking assumptions.
- Feature gates are explicit through flag bits such as hugepage allowance, storage-key usage, and export-on-unmap.
- No dedicated tests live here; validation is mainly through guest faulting, shadow invalidation, dirty logging, and protected-virtualization flows elsewhere in s390 KVM.
