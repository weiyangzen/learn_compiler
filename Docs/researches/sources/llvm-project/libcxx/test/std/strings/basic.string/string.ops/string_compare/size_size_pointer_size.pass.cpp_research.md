# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_pointer_size.pass.cpp

## Purpose

This libc++ conformance test validates `basic_string::compare(size_type pos, size_type n1, const charT* s, size_type n2) const`, marked by the file comment as `constexpr` since C++20. The test focuses on the overload where the right-hand character sequence has an explicit length `n2`, so embedded length semantics are independent of null termination.

The case tables cover many combinations of receiver substring start position, requested receiver substring length, pointer argument, and explicit comparison length. They verify empty ranges, truncated receiver substrings, exact matches, prefix ordering, lexicographic ordering after nonzero positions, and out-of-range start positions.

## Important APIs/Data Structures

- `sign(int x)`: reduces implementation compare results and expected values to sign-only comparisons.
- `test(const S& s, S::size_type pos, S::size_type n1, const S::value_type* str, S::size_type n2, int x)`: helper that invokes `s.compare(pos, n1, str, n2)` for valid positions and checks `std::out_of_range` for invalid positions when runtime exceptions are available.
- `test0<S>()` through `test11<S>()`: large table shards returning `bool`. They partition the extensive matrix of cases so each function remains usable in runtime and compile-time contexts.
- `test<S>()`: calls all twelve table shards for a given string type and, in C++20+ modes, separately `static_assert`s every shard.
- `main`: instantiates the test for `std::string` and, in C++11 and later, for `std::basic_string<char, std::char_traits<char>, min_allocator<char>>`.

## Control Flow

`main` drives the runtime test by calling `test<std::string>()` and conditionally the `min_allocator` instantiation. `test<S>()` sequentially executes `test0<S>()` through `test11<S>()`.

Each table shard calls the shared `test` helper repeatedly. On valid `pos` values, the target overload is called and the sign of the returned compare result is asserted. On invalid `pos` values, the helper enters the exception path unless exceptions are disabled or the code is being constant-evaluated. In C++20+ modes, `test<S>()` also emits one `static_assert` per table shard, giving smaller constexpr failure locations than a single monolithic assertion.

## Dependencies

- Standard headers: `<string>`, `<stdexcept>`, and `<cassert>`.
- libc++ test support: `min_allocator.h` and `test_macros.h`.
- `TEST_CONSTEXPR_CXX20` marks helpers and table shards for C++20 constexpr validation while remaining usable in older standards.
- `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, and `TEST_IGNORE_NODISCARD` control the invalid-position exception checks.
- `TEST_STD_VER` selects the allocator instantiation and C++20 static assertions.

## Integration Points

This file belongs to the libc++ `basic_string` compare overload tests. It is the explicit-length pointer counterpart to `size_size_pointer.pass.cpp`, and its expected behavior should align with the standard substring comparison rules shared by the other `string_compare` tests.

As a `.pass.cpp` libc++ test, it integrates with the lit test harness through ordinary compile-and-run success. Its C++20 branch additionally integrates with compile-time testing by asserting every table shard in constant evaluation.

## Risks

- The right-hand length `n2` is authoritative for this overload. Treating it like the null-terminated pointer overload would miss important behavior where `n2` is shorter than the literal or zero.
- The file is table-heavy and therefore sensitive to transcription errors in expected signs. The `sign` helper reduces portability risk but cannot protect against a wrong expected ordering direction.
- Invalid-position checks are not active in no-exception configurations and are skipped during constant evaluation. Runtime exception coverage must be interpreted with those macros in mind.
- Requested receiver length `n1` can exceed the remaining receiver length; correct behavior is to compare the clamped substring, not to throw.
- The table is split across twelve functions. Adding cases requires preserving both runtime calls and C++20 `static_assert` coverage for the relevant shard.

## Test/Build Signals

- Runtime pass signal: `test<std::string>()` and the optional `min_allocator` instantiation complete without failed assertions.
- C++20+ compile-time pass signal: all twelve `static_assert(testN<S>())` checks compile for each instantiated string type.
- Explicit-length behavior signal: cases with `n2 == 0`, short `n2`, exact `n2`, and long literals verify that the overload uses the supplied length rather than `traits::length`.
- Exception signal: with exceptions enabled, `pos > s.size()` calls throw `std::out_of_range`.
