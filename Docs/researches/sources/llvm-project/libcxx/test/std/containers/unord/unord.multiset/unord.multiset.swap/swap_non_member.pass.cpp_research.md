# Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/unord.multiset.swap/swap_non_member.pass.cpp

## Purpose
This runtime conformance test validates non-member swap for unordered_multiset for `std::unordered_multiset` in the libc++ unordered-container test suite. The leading standard synopsis targets `void swap(unordered_multiset& x, unordered_multiset& y);`.

## Important APIs and Data Structures
- Primary container under test: `std::unordered_multiset`.
- Targeted API surface: `unordered_set`, `unordered_multiset`, `bucket_count`, `bucket`, `count`, `find`, `get_allocator`, `hash_function`, `begin`, `end`, `cbegin`, `cend`, `key_eq`, `load_factor`.
- Local or aliased types visible in the test: `Hash`, `Compare`, `Alloc`, `C`, `P`, `Value`, `Pred`, `unordered_multiset`.
- Test functions/templates visible in the file: `main`.

## Control Flow
- Execution enters `main`, builds one or more container instances, performs the operation under test, and checks postconditions with assertions or compile-time predicates.
- Conditional blocks adapt the exercised cases to the active C++ standard level.
- The same behavior is checked with `min_allocator` where the test supports C++11-and-later allocator constraints.

## Dependencies
- Standard/library includes: `<unordered_set>`, `<cassert>`, `<cstddef>`.
- Local test-support includes: `test_macros.h`, `../../../test_compare.h`, `../../../test_hash.h`, `test_allocator.h`, `min_allocator.h`.

## Integration Points
- Exercises the public `<unordered_set>` interface for `std::unordered_multiset` as consumed by libc++ standard conformance tests.
- Uses `test_macros.h` for standard-version gates and libc++ assertion helpers.
- Connects to local libc++ test helpers for custom hashers, equality predicates, allocators, and non-default constructible value types.

## Risks
- Allocator propagation, equality, and construction requirements are easy to regress because several overloads differ only by allocator argument position.

## Test and Build Signals
- Build signal is successful compilation; run signal is process exit 0 after all `assert` and `LIBCPP_ASSERT` checks pass.
- Assertion/verification mechanisms present: `assert(`, `LIBCPP_ASSERT`, `test_`.
- Representative checked expressions include: `c1.bucket_count() == 0`, `c1.size() == 0`, `c1.hash_function() == Hash(2)`, `c1.key_eq() == Compare(2)`.
