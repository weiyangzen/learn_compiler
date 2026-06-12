# Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/unord.multiset.cnstr/size.compile.fail.cpp

## Purpose
Researches libc++ conformance coverage for unordered_multiset negative compile coverage for size/bucket-count constructor forms with nonconstructible hash/equality support types. The test documents expected standard-library behavior for duplicate-preserving unordered associative containers, with assertions or compile-time constraints targeted at the specific overload family in this source file.

## Important APIs/Data Structures
- Primary container/data model: `std::unordered_multiset` specializations, `min_allocator` test helper, `test_allocator` test helper, `test_hash` test helper, `test_compare` test helper, `NotConstructible` test helper, `size_type`.
- API surface exercised: `empty` (empty-state observer), `size` (element count observer), `load_factor` (size-to-bucket ratio observer), `max_load_factor` (load-factor policy observer/mutator), `get_allocator` (allocator observer), `hash_function` (hasher observer), `key_eq` (key equality observer), `begin` (iterator access), `end` (iterator sentinel access), `bucket_count` (bucket count observer).
- The data sets are intentionally small and duplicate-heavy so that equivalence classes, not uniqueness, drive the expected results.

## Control Flow
Builds deliberately invalid expressions and relies on libc++ expected-diagnostic or compile-fail handling instead of runtime assertions. Repeats important cases with `min_allocator` to catch allocator-traits assumptions beyond `std::allocator`. Uses stateful test allocators where allocator identity or propagation is part of the contract.

## Dependencies
`<unordered_set>`, `<cassert>`, `"test_macros.h"`, `"../../../NotConstructible.h"`, `"../../../test_compare.h"`, `"../../../test_hash.h"`, `"test_allocator.h"`, `"min_allocator.h"`.

## Integration Points
- Sits in the libc++ standard conformance suite for `std::unordered_multiset` under `test/std/containers/unord/unord.multiset`.
- Complements the constructor subdirectory by isolating one overload family or trait requirement from the broader unordered_multiset API tests.

## Risks
- Constructor and assignment overload sets are sensitive to allocator propagation, copied hash/equality state, CTAD ambiguity, and standard-version availability.
- Negative tests are fragile if diagnostics, constraint locations, or extension modes change without preserving the intended ill-formed behavior.

## Test/Build Signals
- Expected mode: compile-fail test; contains 18 assertion/static-assert style checks.
- A passing result means the selected unordered_multiset overloads compile in the intended language modes and preserve duplicates, allocator state, iterator categories, and bucket-policy observations relevant to this file.
- A failure should be interpreted as a localized regression in this unordered_multiset contract before broadening investigation beyond the listed source.
