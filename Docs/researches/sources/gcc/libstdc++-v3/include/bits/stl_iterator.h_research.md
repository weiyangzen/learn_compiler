# Research: sources/gcc/libstdc++-v3/include/bits/stl_iterator.h

## Purpose
This header is libstdc++'s main iterator-adaptor implementation file behind `<iterator>`. It layers higher-level iterator types on top of the base iterator traits: classic adaptors such as `reverse_iterator`, output inserters, and `__normal_iterator`; move-aware wrappers such as `move_iterator`; and newer ranges-oriented adaptors such as `common_iterator`, `counted_iterator`, and `basic_const_iterator`. It also provides internal unwrap/rewrap helpers that let algorithms recover underlying iterators for optimized implementations.

## Important APIs/Data Structures
- Reverse traversal:
  - `reverse_iterator`
  - comparison/difference operators
  - `__make_reverse_iterator` and `make_reverse_iterator`
- Output inserters:
  - `back_insert_iterator` / `back_inserter`
  - `front_insert_iterator` / `front_inserter`
  - `insert_iterator` / `inserter`
- Container-facing wrapper:
  - `__gnu_cxx::__normal_iterator`
- Move-based traversal:
  - `move_sentinel`
  - `move_iterator`
  - `make_move_iterator`
  - `__make_move_if_noexcept_iterator`
- Ranges-era adaptors:
  - `common_iterator<_It, _Sent>`
  - `counted_iterator<_It>`
  - `basic_const_iterator<_It>`
  - `const_iterator`, `const_sentinel`, `make_const_iterator`, `make_const_sentinel`
- Internal algorithm integration helpers:
  - `__niter_base`
  - `__miter_base`
  - `__niter_wrap`
  - deduction-guide helpers `__iter_key_t`, `__iter_val_t`, `__iter_to_alloc_t`

## Control Flow
1. `reverse_iterator` stores a base iterator and inverts motion semantics:
   - dereference works through a decremented temporary copy
   - `++` decrements the base iterator
   - comparisons reverse the underlying order
2. Output inserter adaptors turn assignment into container mutation:
   - `back_insert_iterator::operator=` calls `push_back`
   - `front_insert_iterator::operator=` calls `push_front`
   - `insert_iterator::operator=` inserts at the stored position and then advances that position
3. `__normal_iterator` wraps otherwise plain iterators, usually pointers, so containers can expose class iterators while preserving the underlying semantics.
4. `move_iterator` forwards traversal to a base iterator but changes dereference behavior to yield move-aware references via `ranges::iter_move` or equivalent legacy machinery.
5. `common_iterator` stores either an iterator or a sentinel in a tagged union and switches behavior based on the active alternative for dereference, increment, comparison, and distance operations.
6. `counted_iterator` pairs a base iterator with a remaining-length counter, updates both during traversal, and treats equality primarily in terms of the remaining count.
7. `basic_const_iterator` wraps an input iterator to present const-qualified reference semantics while preserving as much category strength as the base iterator supports.
8. The closing `__niter_base`/`__niter_wrap` helpers let algorithms unwrap adaptors such as `__normal_iterator`, `reverse_iterator`, or `move_iterator`, operate on simpler underlying iterators, and then reconstruct the original iterator type for results.

## Dependencies
- Direct includes:
  - `<bits/cpp_type_traits.h>`
  - `<bits/stl_iterator_base_types.h>`
  - `<ext/type_traits.h>`
  - `<bits/move.h>`
  - `<bits/ptr_traits.h>`
  - plus `<type_traits>`, `<compare>`, `<new>`, `<bits/exception_defines.h>`, `<bits/iterator_concepts.h>`, `<bits/stl_construct.h>`, and `<bits/utility.h>` in newer language modes
- The file is heavily controlled by feature macros for concepts, ranges, three-way comparison, tuple-like support, and debug mode

## Integration Points
- Container iterators for `std::vector`, `std::basic_string`, and similar types are typically `__normal_iterator` wrappers defined here.
- Generic algorithms use output inserters, reverse iterators, and move iterators from this file as standard adaptor vocabulary.
- Ranges support in newer standard modes depends on `common_iterator`, `counted_iterator`, and `basic_const_iterator` to bridge iterator/sentinel and const-view patterns.
- Internal helpers explicitly mention use in optimized algorithms such as `std::copy` and `std::fill`, where unwrapping enables pointer-like fast paths.
- The file builds directly on `stl_iterator_base_types.h` traits and must remain behaviorally aligned with `stl_iterator_base_funcs.h` dispatch expectations.

## Risks
- This file mixes legacy iterator models with C++20 ranges/concepts, so overload sets and conditional members are complex and vulnerable to ambiguity regressions.
- `reverse_iterator` documents a known reference-validity caveat around dereference and temporary iterator manipulation.
- `common_iterator` manages a manual tagged union with custom copy/move/destruction paths; mistakes here would be correctness-critical and hard to debug.
- `insert_iterator` mutates stored container position after each insertion, so semantic assumptions differ across containers and invalidation-sensitive call sites.
- Unwrap/rewrap helpers are performance-critical and correctness-sensitive because many optimized algorithms rely on them to preserve both result position and adaptor type.

## Test/Build Signals
- The file spans virtually the entire `<iterator>` surface, so library conformance suites across pre-ranges and ranges-enabled modes strongly exercise it.
- Numerous defect-report comments and conditional overloads indicate the implementation has been repeatedly patched for standard wording and ambiguity fixes.
- Debug integration via `<debug/stl_iterator.h>` and `_Safe_iterator` forward declarations shows this header participates in checked-iterator builds as well as release builds.
- Because many facilities are `constexpr`, constrained, and noexcept-sensitive, compile-time test coverage is at least as important as runtime behavioral coverage here.
