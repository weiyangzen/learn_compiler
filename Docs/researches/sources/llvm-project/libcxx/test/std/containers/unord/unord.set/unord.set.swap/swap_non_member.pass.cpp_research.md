# Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.set/unord.set.swap/swap_non_member.pass.cpp

## Purpose
Exercises the non-member `swap(std::unordered_set&, std::unordered_set&)` overload and verifies that contents, observers, allocators, buckets, and iterator-reachable sizes remain correct after exchange.

## Important APIs/Data Structures
`std::unordered_set`, non-member `swap`, `test_hash`, `test_equal_to`, `test_allocator`, `min_allocator`, bucket/load-factor observers, and set lookup/count APIs.

## Control Flow
The test builds populated and empty sets in several allocator configurations, swaps them, and checks both directions: element membership, sizes, allocator identity where relevant, hash/equality observers, bucket iteration distances, and load factor relationships.

## Dependencies
Depends on the libc++ unordered-set test helpers for custom hash/equality/allocator behavior plus standard `<unordered_set>` and assertion headers.

## Integration Points
Integrated into the libc++ test suite under the unordered associative container constructor/swap directories; lit annotations control standard-version availability and `.compile.*` suffixes distinguish compile-only or expected-failure coverage.

## Risks
Swap tests can miss regressions if they only check sizes; this file deliberately checks membership and observer state, so future edits should preserve both container-content and policy-object assertions.

## Test/Build Signals
Test/build signals: `no explicit lit feature restriction in this file`; 268 assertion-like checks; helper symbols observed: `swap`, `main`. Passing the libc++ lit test confirms the behavior for this overload family.
