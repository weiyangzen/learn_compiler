# Research: sources/gcc/libstdc++-v3/include/bits/indirect.h

## Purpose
This C++26-oriented internal header implements libstdc++ support for the new vocabulary wrappers `std::indirect` and `std::polymorphic`. Both types own heap-allocated objects while presenting value-like interfaces, with allocator-aware semantics and explicit handling for moved-from valueless states.

## Important APIs/data structures
- `indirect<_Tp, _Alloc>` stores a single owned `_Tp` through allocator-managed pointer `_M_objp` and allocator `_M_alloc`.
- `polymorphic<_Tp, _Alloc>` stores a dynamically-typed object derived from `_Tp` behind a control block, enabling deep-copy semantics for polymorphic class hierarchies.
- `__is_indirect` marks `indirect` specializations for constraints that must reject nested comparisons/constructors.
- Deduction guides support `indirect(value)` and allocator-tagged construction.
- `hash<indirect<...>>` hashes the pointed-to value and uses a fixed sentinel hash for `valueless_after_move`.
- `polymorphic::_Obj` is the abstract control block; `_Obj_impl<_Up>` embeds the concrete `_Up` object and virtual `_M_manage` operations for dispose/copy/move cloning.

## Control flow
- `indirect` constructors funnel into `_M_make_obj_chk` / `_M_make_obj`, which use scoped allocation helpers to allocate and construct the owned object. Copy construction deep-copies when the source is non-null; move construction steals the pointer unless allocator mismatch requires reallocation.
- `indirect::operator=` handles self-assignment first, then chooses between in-place assignment, clone-and-reset, or allocator propagation depending on `propagate_on_container_*` traits and allocator equality.
- `indirect::operator*` and `operator->` expose the underlying object, with assertion-based null checks on dereference and a nullable pointer result for arrow access.
- Destruction and replacement route through `_M_reset`, which destroys and deallocates the current object before storing a new pointer.
- `polymorphic` mirrors the same allocator-aware copy/move structure, but cloning is virtualized through `_Obj::_M_manage`. `_Op::_Copy` creates a new `_Obj_impl<U>` with copied concrete value, `_Op::_Move` clones via move construction, and `_Op::_Dispose` destroys the embedded object then deallocates the control block.
- `polymorphic` dereference goes through `_M_objp->_M_objp`, separating control-block ownership from the actual user-facing object pointer.

## Dependencies
- Feature gating comes from `<bits/version.h>` via `__glibcxx_indirect` and `__glibcxx_polymorphic`.
- Memory and allocator infrastructure: `<bits/allocator.h>`, `<bits/alloc_traits.h>`, `<bits/allocated_ptr.h>`, `<bits/uses_allocator.h>`, `<bits/memory_resource.h>`.
- Utility/comparison support: `<compare>`, `<initializer_list>`, `<bits/utility.h>`, `<bits/functional_hash.h>`.

## Integration points
- Public exposure is through `<memory>`-adjacent standard library surface once the corresponding feature-test macros are enabled.
- `pmr::indirect` and `pmr::polymorphic` alias these templates with `polymorphic_allocator`.
- The implementation leans on allocator trait propagation and equality rules, so it integrates with user allocators and polymorphic memory resources exactly like standard containers do.
- `polymorphic` is intended for class hierarchies where value semantics should preserve dynamic type; its `_Obj_impl` machinery is the integration point between abstract base type `_Tp` and concrete derived types `_Up`.

## Risks
- Both templates rely on `_Tp` being complete at destruction/reset points; the code enforces this with `static_assert(sizeof(_Tp) != 0)`.
- `indirect` allows a valueless moved-from state; callers that assume `operator->` or `operator*` is always valid can trip assertions or observe null pointers.
- `polymorphic` copyability depends on the concrete derived type being copy-constructible. Constraint failures can surface far from user call sites.
- Allocator-mismatch move paths are subtle: they may turn an apparent move into an allocate-and-move-clone operation with different exception and performance characteristics.
- `polymorphic` notes a missing small-object optimization, so every object currently lives in a heap-allocated control block.

## Test/build signals
- This header is mostly inline/template code, so compilation through feature-enabled standard library tests is the primary build signal.
- Regression pressure should come from tests covering allocator propagation, moved-from states, comparisons, hashing, `pmr` aliases, and polymorphic deep-copy behavior across derived types.
- Comments referencing LWG issue 4251 and PRs such as `c++/99599` and `c++/110714` signal that this file carries standards-defect and compiler-bug workarounds that merit targeted regression coverage.
