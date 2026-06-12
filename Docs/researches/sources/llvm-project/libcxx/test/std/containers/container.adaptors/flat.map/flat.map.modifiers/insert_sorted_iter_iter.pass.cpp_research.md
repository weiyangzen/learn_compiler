# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/insert_sorted_iter_iter.pass.cpp

## Purpose
Validates `flat_map::insert(sorted_unique_t, InputIterator, InputIterator)` for sorted-unique input ranges and merging into an existing map without replacing duplicate keys.

## Important APIs/Data Structures
Key API is `m.insert(std::sorted_unique, first, last)`. The file defines `CanInsert` to enforce the InputIterator constraint and checks pointer and `cpp17_input_iterator` acceptance while rejecting non-iterators and C++20 input-only iterators.

## Control Flow
`test<KeyContainer, ValueContainer>()` inserts `{1,2,3}`, then inserts `{0,2,4}` and asserts the duplicate key 2 keeps its original mapped value. The top-level test repeats this for vector, deque when not constexpr, `MinSequenceContainer`, and `min_allocator` vectors, then runs the shared insert-range exception test outside constant evaluation.

## Dependencies
Depends on `<flat_map>`, libc++ test macros, custom sequence containers such as `MinSequenceContainer`, allocator probes such as `min_allocator` or `test_allocator`, and flat-map helpers where transparent comparators or exception containers are needed.

## Integration Points
Exercises the public `std::flat_map` adaptor against libc++'s separated key/value storage model, iterator facade, comparator plumbing, and constexpr test matrix.

## Risks
The sorted-unique tag assumes caller-provided ordering and uniqueness; regressions could mishandle duplicate collisions, iterator-category constraints, allocator-backed containers, or libc++'s clear-on-exception recovery path.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
