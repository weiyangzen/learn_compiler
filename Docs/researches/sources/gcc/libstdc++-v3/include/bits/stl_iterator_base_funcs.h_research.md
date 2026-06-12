# Research: sources/gcc/libstdc++-v3/include/bits/stl_iterator_base_funcs.h

## Purpose
This header implements the generic iterator utility algorithms that sit on top of the base iterator traits: chiefly `distance`, `advance`, `next`, and `prev`. It also contains the internal dispatch helpers that choose between linear and constant-time implementations based on iterator category or, in newer modes, on C++20 iterator concepts when those are stronger than the legacy category tags.

## Important APIs/Data Structures
- Internal distance dispatch:
  - `__distance(__first, __last, input_iterator_tag)`
  - `__distance(__first, __last, random_access_iterator_tag)`
  - deleted `__distance(..., output_iterator_tag)` in C++11+
- Public distance API:
  - `distance`
- Internal advance dispatch:
  - `__advance(..., input_iterator_tag)`
  - `__advance(..., bidirectional_iterator_tag)`
  - `__advance(..., random_access_iterator_tag)`
  - deleted `__advance(..., output_iterator_tag)` in C++11+
- Public navigation APIs:
  - `advance`
  - `next`
  - `prev`
- Internal concept-era helpers:
  - `__detail::__iter_category_converts_to_concept`
  - `__detail::__promotable_iterator`
  - `__iter_concept_or_category`
  - `__is_any_random_access_iter`
  - `_GLIBCXX_ITER_MOVE`

## Control Flow
1. `distance` dispatches to `__distance` using `__iterator_category` for legacy iterators.
2. In concept-enabled builds, `distance` first checks `__detail::__promotable_iterator`; if the iterator's C++20 concept is stronger than its legacy category, it bypasses category dispatch and explicitly chooses the random-access or input path.
3. The input-iterator `__distance` walks from `first` to `last`, incrementing a counter. The random-access overload returns `last - first` directly.
4. `advance` follows the same pattern: concept-aware fast-path first, otherwise category-based dispatch.
5. Internal `__advance` implementations handle three behaviors:
   - input iterators: repeated `++`
   - bidirectional iterators: repeated `++` or `--` depending on sign
   - random-access iterators: `+=`, with special cases for compile-time `+1` and `-1`
6. `next` and `prev` are thin wrappers that copy an iterator, call `advance`, and return the moved copy.

## Dependencies
- Direct includes:
  - `<bits/concept_check.h>` for legacy concept requirement macros
  - `<debug/assertions.h>` for runtime assertions such as nonnegative advance on input iterators
  - `<bits/stl_iterator_base_types.h>` for categories, traits, and helper aliases
- Forward declarations for internal list iterators show the file participates in ABI-sensitive overload selection for libstdc++ container iterators

## Integration Points
- `stl_heap.h` uses `std::distance` from this file to convert iterator ranges into heap index lengths.
- `stl_iterator.h` relies on category and concept helpers compatible with the dispatch decisions made here.
- The `_GLIBCXX_ITER_MOVE` macro bridges old algorithm code and newer ranges-based move semantics, giving downstream algorithms a single internal hook.
- Any generic algorithm in libstdc++ that needs iterator displacement or range sizing ultimately depends on these functions.

## Risks
- The dual-dispatch model for legacy categories and C++20 concepts is subtle; regressions can silently turn constant-time operations into linear ones or vice versa.
- `advance` on input iterators asserts nonnegative distances, so callers that accidentally pass negative values only fail in checked/asserting builds.
- The deleted output-iterator overloads improve diagnostics but can expose compatibility issues in older generic code that previously failed more obscurely.
- Small trait mismatches in upstream iterator types can route execution into the wrong helper and break correctness or complexity guarantees.

## Test/Build Signals
- The file contains both compile-time concept checks and runtime assertions, so it is validated by a mix of template-conformance tests and debug builds.
- `__always_inline__` and `constexpr` annotations suggest these utilities are expected to disappear into algorithm call sites and therefore receive broad build coverage.
- Any standard library tests for iterator complexity, `std::next`/`std::prev`, or ranges-era iterator promotion behavior would exercise this file directly.
