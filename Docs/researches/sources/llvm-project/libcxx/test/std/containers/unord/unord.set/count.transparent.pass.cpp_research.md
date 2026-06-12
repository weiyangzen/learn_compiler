# Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.set/count.transparent.pass.cpp

## Purpose
This runtime conformance test validates heterogeneous count lookup for `std::unordered_set` in the libc++ unordered-container test suite. The leading standard synopsis targets `size_type count(const K& k) const;`.

## Important APIs and Data Structures
- Primary container under test: `std::unordered_set`.
- Targeted API surface: `unordered_set`, `count`, `key_eq`, `size`, `hasher`, `key_equal`.
- Local or aliased types visible in the test: `key_type`, `S`, `Key`, `T`, `Hash`, `Pred`, `Alloc`, `unordered_set`.
- Test functions/templates visible in the file: `main`.

## Control Flow
- Execution enters `main`, builds one or more container instances, performs the operation under test, and checks postconditions with assertions or compile-time predicates.
- Transparent and non-transparent hasher/equality combinations are compared to confirm whether heterogeneous lookup avoids key construction.

## Dependencies
- Standard/library includes: `<unordered_set>`.
- Local test-support includes: `test_transparent_unordered.h`.

## Integration Points
- Exercises the public `<unordered_set>` interface for `std::unordered_set` as consumed by libc++ standard conformance tests.
- Connects to `test_transparent_unordered.h`, which supplies stored/probe key wrappers and transparent lookup validation helpers.

## Risks
- Heterogeneous lookup can silently regress by adding unintended `key_type` conversions or by failing to require transparent hash and equality predicates together.

## Test and Build Signals
- Lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Build signal is successful compilation; run signal is process exit 0 after all `assert` and `LIBCPP_ASSERT` checks pass.
- Assertion/verification mechanisms present: `test_`.
