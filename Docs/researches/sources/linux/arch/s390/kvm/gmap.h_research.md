# Research: sources/linux/arch/s390/kvm/gmap.h

## Purpose
`gmap.h` defines the public shape of the s390 KVM guest address-space object and the inline helpers that higher layers use to query gmap flags, manage references, react to prefix/VSIE invalidation, and perform wrapped PTE/CRSTE exchanges with notification handling.

## Important APIs/Data Structures
- `struct gmap` carries flags, ASCE state, parent/child relationships, reverse mappings, shadow metadata, and a refcount.
- `enum gmap_flags` defines major behavioral modes such as shadow, ucontrol, hugepage allowance, pfault, storage keys, CMM, and export-on-unmap.
- Public lifecycle/manipulation declarations cover creation, linking, unmap, aging, shadowing, reverse maps, storage-key enablement, PV destroy, and hugepage splitting.
- Inline wrappers: `uses_skeys()`, `uses_cmm()`, `pfault_enabled()`, `is_ucontrol()`, `is_shadow()`, `owns_page_tables()`, `gmap_get()`, `gmap_put()`.
- Exchange wrappers `_gmap_ptep_xchg()` and `_gmap_crstep_xchg_atomic()` add prefix and VSIE invalidation side effects on top of the raw `dat.h` entry-update primitives.

## Control Flow
- The header organizes gmap mutations around wrapped exchange helpers. When a mapping changes, the wrapper checks prefix and VSIE notification bits, triggers unmap/unshadow events if required, updates dirty state on backing pages, and only then delegates to `dat` entry exchange.
- Reference management is centralized through `gmap_get()` and `gmap_put()`, with `gmap_put()` disposing the object when the refcount reaches zero.
- Inline wrappers around `_gmap_unmap_prefix()` and `_gmap_handle_vsie_unshadow_event()` let callers choose whether they already hold `children_lock` or need the helper to acquire it.

## Dependencies
- `dat.h` provides ASCE types, PTE/CRSTE/PGSTE layouts, and low-level exchange primitives.
- Core kernel types for lists, spinlocks, radix trees, and refcounts are required indirectly through the included headers.
- `gmap.c` provides the implementation behind the declared non-inline APIs.

## Integration Points
- `gmap.c` uses the inline wrappers heavily to keep prefix and shadow invalidation logic consistent across many mapping update sites.
- `gaccess.c` and `faultin.c` consume the public declarations for shadow faults and mapping installation.
- Higher s390 KVM code can query mode flags through the inline predicates instead of duplicating bit tests.

## Risks
- The inline exchange wrappers embed observable side effects, so bypassing them and calling raw `dat` helpers directly would skip prefix refresh or VSIE unshadowing.
- Refcount correctness matters because shadow gmapped structures can be shared and invalidated asynchronously.
- Flag semantics are compact but central; a wrong flag combination changes ownership, hugepage policy, or shadow behavior globally for the gmap.

## Test/Build Signals
- The header encodes several lock expectations with `lockdep_assert_held()` and `lockdep_assert_not_held()` inside the exchange wrappers.
- `gmap_is_shadow_valid()` provides a narrow validation rule for shadow reuse, which is a useful behavioral contract for callers.
- There are no tests here; confidence comes from compile-time API consistency and the runtime invariant checks in the inline wrappers.
