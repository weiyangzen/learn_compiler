# Research: sources/gcc/libstdc++-v3/include/bits/stl_vector.h

## Purpose
This file is the implementation header for `std::vector`. It defines the storage base class, allocator and sanitizer plumbing, the container's public API surface, and the internal algorithms used to initialize, grow, shrink, assign, insert, erase, and move vector storage.

## Important APIs/Data Structures
`_Vector_base<_Tp, _Alloc>` owns allocation state. Its nested `_Vector_impl_data` stores the canonical three-pointer layout: `_M_start`, `_M_finish`, and `_M_end_of_storage`. `_Vector_impl` inherits both allocator state and pointer state, making the base class the storage/allocator carrier for `vector`.

The `vector<_Tp, _Alloc>` class itself exposes the standard container API plus newer range-based entry points such as `assign_range`, `insert_range`, and `append_range` when the relevant feature macros are enabled.

Important internal helpers include `_Guard_alloc` for exception-safe deallocation of newly-allocated storage, `_Temporary_value` for staging elements during insertion/reallocation, `_M_allocate_and_copy`, `_M_replace_storage`, `_M_range_initialize`, `_M_fill_initialize`, `_M_default_initialize`, `_M_fill_assign`, `_M_fill_insert`, `_M_realloc_insert`, `_M_realloc_append`, `_M_erase_at_end`, and `_M_move_assign`.

Allocator-specific ASan integration is implemented through `_Vector_impl::_Asan`, `_Reinit`, and `_Grow`. Those helpers annotate the valid and invalid portions of contiguous storage for address sanitizer builds when `std::allocator` is in use.

## Control Flow
Construction dispatches based on the source shape. Count/value constructors use `_M_fill_initialize` or `_M_default_initialize`. Range constructors split between input iterators and forward-or-better iterators. Input iterators append one element at a time inside a try/catch block; forward iterators precompute distance, allocate once, and use `__uninitialized_copy_a`.

Capacity growth follows an in-place versus reallocate split. `push_back` constructs at `_M_finish` when spare capacity exists; otherwise it delegates to `_M_realloc_append`. Insert and emplace operations follow the same pattern through `_M_insert_aux`, `_M_realloc_insert`, and `_M_emplace_aux`.

`append_range` shows the modern control flow clearly. For forward or sized ranges it measures the range, checks whether existing capacity can absorb it, and either appends directly or allocates a new block, copies the incoming range into the tail, then relocates or moves existing elements into the new block. For single-pass input ranges it fills remaining capacity first, then copies leftovers into a temporary vector and re-enters the fast path.

Move assignment has a constant-time path when allocator propagation or allocator equality allows stealing storage. Otherwise it degrades to element-wise move assignment and clears the source.

Erasure and `clear()` funnel through `_M_erase_at_end`, which destroys live elements in a tail range and updates `_M_finish`. `swap()` exchanges pointer triples and then delegates allocator swap behavior to traits.

## Dependencies
This file depends on iterator utilities, exception helpers, concept checks, debug assertions, and newer ranges support from `<bits/ranges_base.h>`, `<bits/ranges_algobase.h>`, and `<bits/ranges_util.h>`. It also depends on the raw-memory algorithms in `stl_uninitialized.h` indirectly through calls such as `std::__uninitialized_copy_a`, `std::__uninitialized_fill_n_a`, `std::__uninitialized_default_n_a`, and `std::__uninitialized_move_a`.

Allocator behavior is mediated through `__gnu_cxx::__alloc_traits` and standard allocator traits. Comparison operators depend on standard algorithm utilities such as `equal`, `lexicographical_compare`, and `lexicographical_compare_three_way`.

## Integration Points
This header is the implementation body behind the public `<vector>` interface. It integrates with allocator traits, ranges, iterator categories, ASan instrumentation, and standard comparison utilities.

The relocation hooks (`_S_use_relocate`, `_S_relocate`) are a direct integration point with the raw-memory layer. When raw relocation is allowed, vector growth can avoid element-wise move/destroy sequences.

The range APIs integrate with C++20/C++23 ranges concepts and utility types such as `ranges::subrange`. The variant-related `_Never_valueless_alt` specialization near the end is another cross-library integration point: it lets `std::variant` reason about whether a vector alternative can be moved without throwing.

## Risks
Iterator and reference invalidation is central here. Every reallocation path rewrites storage ownership, so callers that assume stability across insert/append/assign/growth operations will break.

Correctness depends on allocator propagation rules. The `swap()` assertion and the split move-assignment logic show that mismatched allocators are a real behavioral boundary, not an implementation detail.

The range APIs introduce overlap hazards. `append_range` explicitly documents and handles overlap by buffering when needed; similar future changes around range insertion would need the same care to avoid self-aliasing corruption.

Growth logic is tuned for performance and exception safety. Bugs in `_Guard_alloc`, `_Temporary_value`, or the relocation-versus-move decision would likely surface as leaks, double-destruction, or corrupted contents only on throwing or move-sensitive element types.

ASan annotations are only enabled for specific allocator configurations. That means sanitizer coverage for custom allocators is weaker than for `std::allocator`.

## Test/Build Signals
The file contains many dialect gates: pre-C++11 compatibility code, C++20 comparisons and concepts, and C++23 container-range APIs. Tests need to hit both old iterator-dispatch paths and modern ranges paths.

Important build signals include length-error throwing in `_M_check_len` and `_S_check_init_len`, the debug-mode assertions around swap preconditions, and the sanitizer hooks guarded by `_GLIBCXX_SANITIZE_STD_ALLOCATOR` and `_GLIBCXX_SANITIZE_VECTOR`.

The comments citing library defect resolutions indicate historically sensitive semantics around constructor dispatch and initialization. Regression tests should stress allocator-sensitive moves, append/insert reallocation, input-range construction, and exception safety during partial construction.
