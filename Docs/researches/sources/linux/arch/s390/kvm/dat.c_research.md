# Research: sources/linux/arch/s390/kvm/dat.c

## Purpose
`dat.c` is the core s390 KVM dynamic address translation implementation for guest mappings. It allocates and frees CRST/page-table layers, walks guest frame ranges, performs atomic entry replacement with TLB invalidation semantics, and manages storage-key and CMMA state attached to guest mappings.

## Important APIs/Data Structures
- `kvm_s390_mmu_cache_topup()` pre-fills `struct kvm_s390_mmu_cache` with CRST, page-table, and reverse-map objects so fault handlers can retry without sleeping in the hot path.
- `dat_set_asce_limit()` grows or shrinks the ASCE depth by wrapping or collapsing top-level CRSTs.
- `__dat_ptep_xchg()` and `dat_crstep_xchg_atomic()` are the central entry-update primitives; they coordinate IPTE/IDTE style invalidation and storage-key transfer.
- `dat_entry_walk()` and `_dat_walk_gfn_range()` are the generic walkers used by `gmap.c` and `gaccess.c` to allocate, split, inspect, or clear mappings.
- `dat_get_storage_key()`, `dat_set_storage_key()`, `dat_reset_skeys()`, `dat_perform_essa()`, `dat_reset_cmma()`, `dat_get_cmma()`, and related helpers expose storage-key/CMMA state to higher KVM layers.
- `dat_get_ptval()` and `dat_set_ptval()` encode metadata in `struct page_table` side fields, notably for ucontrol translation metadata.

## Control Flow
- MMU-cache setup starts in `kvm_s390_mmu_cache_topup()`, then fault-resolution callers consume cache entries through inline allocators from `dat.h`.
- ASCE resizing in `dat_set_asce_limit()` repeatedly unwraps top-level tables when shrinking and allocates wrapper tables when expanding.
- Entry updates funnel through `__dat_ptep_xchg()` for PTEs and `dat_crstep_xchg_atomic()` for CRST entries. Both paths distinguish valid-to-valid, valid-to-invalid, and invalid-to-valid transitions and preserve storage-key semantics when `uses_skeys` is enabled.
- The walking layer builds on callback-style traversal. Helpers such as `dat_reset_skeys()`, `dat_set_slot()`, `dat_test_age_gfn()`, `dat_reset_cmma()`, and `dat_get_cmma()` supply per-entry callbacks and let `_dat_walk_gfn_range()` iterate until a range is completed or needs rescheduling.
- Slot management uses tokenized invalid entries (`_DAT_TOKEN_NONE`, `_DAT_TOKEN_PIC`) so holes can still carry guest-visible failure information.
- CMMA and ESSA helpers reuse the same walkers but operate on PGSTE side state instead of only on present mappings.

## Dependencies
- Linux MM internals: page allocation, page-table helpers, swap/page-state interfaces, `pagewalk`, and dirty/young tracking.
- s390-specific translation and invalidation helpers from `asm/`: CRDTE/CSPG/IPTE/IDTE related helpers, DAT bit layouts, storage-key access, and TLB flushing.
- `dat.h` supplies nearly all entry formats, walkers, constructors, and MMU-cache helpers used here.

## Integration Points
- `gmap.c` relies on `dat_entry_walk()`, `_dat_walk_gfn_range()`, `__dat_ptep_xchg()`, and `dat_crstep_xchg_atomic()` to implement guest-map aging, unmap, dirty-log sync, shadowing, and fault linking.
- `faultin.c` eventually reaches `gmap_link()`, which depends on `dat.c` walkers and constructors for actual mapping installation.
- `gaccess.c` uses storage-key queries and walker behavior to enforce access-key checks and to build shadow mappings for VSIE/ucontrol paths.
- Header-exposed CMMA/storage-key APIs are also the boundary to migration, reclaim, and secure-guest state handling elsewhere in s390 KVM.

## Risks
- Entry replacement is race-sensitive: invalidation ordering, `mmu_lock` coverage, and compare-exchange failure handling must remain consistent or guest mappings can be observed with stale permissions.
- Storage-key migration is subtle; invalidating or moving mappings without synchronizing PGSTE and hardware storage keys would corrupt protection/reference state.
- Tokenized holes mean callers must distinguish "invalid mapping" from "guest-visible programmed hole" rather than assuming all invalid entries are equivalent.
- Many walkers are resumable and may return a continuation GFN; callers that ignore restart semantics can miss part of a range.
- Large-page handling and prefix/vSIE notification bits interact with upper layers, so incorrect CRSTE classification can break shadow invalidation or prefix refresh.

## Test/Build Signals
- The file is heavily guarded by architecture contracts rather than local unit tests: atomic update helpers, storage-key primitives, and TLB invalidation helpers must all compile against s390-specific headers.
- Build-time confidence comes from the strict bitfield layouts and inline contracts in `dat.h`, while runtime checking comes from retry loops, callback return codes, and lock assumptions documented around entry exchange.
- There are no direct tests in this file; validation is mainly by successful kernel build for s390 KVM and by higher-level VM fault, dirty-tracking, and storage-key behavior.
