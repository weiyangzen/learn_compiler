# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/alg.sorting/assert.sort.invalid_comparator/invalid_comparator_utilities.h

## Purpose
This helper header turns textual invalid-comparator matrices into reusable fixtures for sorting assertion tests.

## Important APIs/Data Structures
`ComparisonResults` parses a `std::string_view` of triples into nested `std::map` storage and exposes `compare(size_t*, size_t*)` plus `size()`. `SortingFixture` owns `std::unique_ptr<std::size_t>` elements, tracks valid raw pointers in a `std::set`, returns pointer vectors through `create_elements`, and exposes `checked_predicate`.

## Control Flow
`ComparisonResults` splits input by line and spaces using ranges views, converts fields with `std::stol`, and stores lookup results. `SortingFixture` creates one stable element per comparison index. The predicate first asserts both pointers belong to the valid fixture set, then delegates to `ComparisonResults::compare`.

## Dependencies
It includes algorithm, assert, cstddef, map, ranges, set, string, string_view, and vector.

## Integration Points
The header is used by invalid-comparator sort and nth-element tests. It isolates data parsing and pointer-validity checks from algorithm-specific assertion expectations.

## Risks
The implementation favors clarity over performance. It assumes every comparator call will be represented in the matrix; missing entries trigger test assertions. Since it captures `this`, fixture lifetime must outlive every algorithm invocation.

## Test/Build Signals
A passing consumer test confirms the tables parse, valid pointer sets catch OOB-like comparator inputs, and comparison lookups cover the algorithms' calls.
