# Research: sources/linux/arch/s390/kvm/dat.h

## Purpose
`dat.h` is the type-and-helper contract for s390 KVM guest translation. It defines software views of PTE/CRSTE/PGSTE/storage-key formats, walker state, MMU-cache objects, guest-fault records, and the inline primitives used by the rest of `arch/s390/kvm` to manipulate guest page tables safely.

## Important APIs/Data Structures
- Bitfield unions: `union pte`, `union pgste`, `union pmd`, `union pud`, `union p4d`, `union pgd`, `union crste`, and `union skey`.
- Table containers: `struct page_table` and `struct crst_table`.
- Walker machinery: `struct dat_walk_ops`, `struct dat_walk`, `dat_entry_walk()`, and `_dat_walk_gfn_range()`.
- Mapping/fault state: `struct guest_fault` and `struct kvm_s390_mmu_cache`.
- Constructors and sentinels: `_pte()`, `_crste_fc0()`, `_crste_fc1()`, `_PTE_EMPTY`, `_CRSTE_EMPTY()`, `_CRSTE_HOLE()`, `crste_is_ucas()`.
- Locking/update helpers: `pgste_get_trylock()`, `pgste_get_lock()`, `pgste_set_unlock()`, `dat_ptep_xchg()`, `dat_crstep_xchg_atomic()`, and `dat_crstep_clear_atomic()`.

## Control Flow
- The header establishes a common flow for page-table mutation: acquire a PGSTE lock, build a replacement entry with constructors/macros, perform exchange with the exported `dat.c` helpers, then release the PGSTE lock.
- MMU-cache lifecycle is intentionally front-loaded. `kvm_s390_new_mmu_cache()` allocates and tops up caches, callers consume preallocated CRST/PT/rmap objects, and `kvm_s390_free_mmu_cache()` tears the cache down.
- Walker users pass callback tables plus flags such as `DAT_WALK_SPLIT`, `DAT_WALK_ALLOC`, `DAT_WALK_LEAF`, and `DAT_WALK_USES_SKEYS`, letting one traversal engine serve aging, slot creation, shadowing, and CMMA work.
- Inline classification helpers such as `crste_leaf()`, `crste_prefix()`, `large_crste_to_phys()`, and `get_level()` guide upper layers through the right mutation path without duplicating bitfield decoding.

## Dependencies
- Linux core headers for radix trees, refcounts, kvm types, and page allocation.
- s390 architecture headers for DAT bit definitions, TLB flush support, and region/segment entry layouts.
- The implementation side in `dat.c` provides the non-inline walker, storage-key, CMMA, and entry-update functions declared here.

## Integration Points
- `gmap.c` depends on nearly every major contract here: `struct guest_fault`, `struct vsie_rmap`, the walk flags, entry constructors, and atomic update helpers.
- `faultin.c` uses `struct guest_fault` and MMU-cache helpers when linking host PFNs into guest maps.
- `gaccess.c` uses ASCE helpers, access to guest-fault metadata, and low-level entry classification for shadow page-table handling.
- Header consumers across s390 KVM share one encoding of software bits such as dirty, young, soft-dirty, prefix notification, and VSIE notification.

## Risks
- The file is dense with bitfield encodings and `_Generic` macros; a layout mistake here silently changes the ABI between KVM software state and s390 hardware translation state.
- Tokenized invalid entries are powerful but easy to misuse if callers treat all invalid entries as empty.
- Many helpers assume surrounding lock context; misuse of `pgste_get_lock()` or exchange helpers outside `mmu_lock` can create hard-to-debug races.
- The walker flags are composable, so incorrect flag combinations can allocate or split tables unexpectedly.

## Test/Build Signals
- Strong compile-time checking is present through multiple `static_assert()`s on union/table sizes.
- Inline helpers encode expected invariants in types and macros, making build failures likely if upstream bit definitions change incompatibly.
- There are no self-tests in the header; confidence comes from successful inclusion by `dat.c`, `gmap.c`, `gaccess.c`, and other s390 KVM translation code.
