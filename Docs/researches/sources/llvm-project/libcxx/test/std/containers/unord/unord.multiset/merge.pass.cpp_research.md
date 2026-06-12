# Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/merge.pass.cpp

## Purpose
Researches libc++ conformance coverage for `std::unordered_multiset` and covers C++17 `merge` between unordered_multisets and compatible unordered_sets, including duplicate transfer behavior. The test documents expected standard-library behavior for duplicate-preserving unordered associative containers, with assertions or compile-time constraints targeted at the specific overload family in this source file.

## Important APIs/Data Structures
- Primary container/data model: `std::unordered_multiset` specializations, `Counter` test helper, `allocator_type`, `hasher`.
- API surface exercised: `merge` (node transfer from source containers).
- The data sets are intentionally small and duplicate-heavy so that equivalence classes, not uniqueness, drive the expected results.

## Control Flow
Creates small unordered_multiset instances, performs the API operation under test, and validates results with assertions over size, counts, iterators, buckets, and stored values. Tracks object lifetime through `Counter` while node handles remove elements from the container without destroying the payload prematurely.

## Dependencies
`<unordered_set>`, `<cassert>`, `"test_macros.h"`, `"Counter.h"`. Lit/test directives: `UNSUPPORTED: c++03, c++11, c++14`.

## Integration Points
- Sits in the libc++ standard conformance suite for `std::unordered_multiset` under `test/std/containers/unord/unord.multiset`.
- Complements neighboring unordered_multiset tests by isolating one observer, modifier, lookup, iterator, or policy surface.

## Risks
- Node and erase operations risk iterator invalidation mistakes, incorrect returned iterators, duplicate-group loss, or allocator-incompatible node handling.

## Test/Build Signals
- Expected mode: UNSUPPORTED: c++03, c++11, c++14; contains 19 assertion/static-assert style checks.
- A passing result means the selected unordered_multiset overloads compile in the intended language modes and preserve duplicates, allocator state, iterator categories, and bucket-policy observations relevant to this file.
- A failure should be interpreted as a localized regression in this unordered_multiset contract before broadening investigation beyond the listed source.
