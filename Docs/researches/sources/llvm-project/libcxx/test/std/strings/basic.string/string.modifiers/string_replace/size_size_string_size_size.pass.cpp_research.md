# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_replace/size_size_string_size_size.pass.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d45c4a7d4efe_0001: lines 1-4024
- chunk_d3dabc3f21f7_0002: lines 4025-6108

## Synthesized Findings

### chunk_d45c4a7d4efe_0001 lines 1-4024

# Chunk Research: chunk_d45c4a7d4efe_0001

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_replace/size_size_string_size_size.pass.cpp`
Line range: 1-4024

## Scope

This chunk is the first part of a libc++ conformance test for:

```cpp
basic_string<charT, traits, Allocator>&
basic_string<charT, traits, Allocator>::replace(
    size_type pos1,
    size_type n1,
    const basic_string<charT, traits, Allocator>& str,
    size_type pos2,
    size_type n2 = npos);
```

The file-level purpose is to validate the `basic_string::replace(size_type, size_type, const basic_string&, size_type, size_type)` overload, including the C++14 defaulted `n2 = npos` form and C++20 constexpr execution. Lines 1-4024 cover the includes, helper test APIs, and a large generated-style matrix of runtime/constexpr test cases from `test0` through most of `test36`, plus the beginning of `test37`.

## APIs And Local Helpers

- `template <class S> TEST_CONSTEXPR_CXX20 void test(...)` is the main helper for the five-argument replace overload with explicit `n2`.
- `template <class S> TEST_CONSTEXPR_CXX20 void test_npos(...)` validates the four-argument overload where `n2` defaults to `S::npos`; this helper is defined in this chunk but not used by the line range itself.
- `template <class S> TEST_CONSTEXPR_CXX20 bool test0()` through `test36()` are complete local case blocks in this chunk. `test37()` starts at line 4009 and is incomplete at chunk end.

The helper signatures are generic over `S`, which is expected to be a `std::basic_string` specialization supporting libc++ test-only invariant checking. The actual instantiations are outside this chunk.

## Control Flow

`test(...)` copies the initial string, branches on bounds validity, then either checks successful replacement behavior or verifies exception behavior:

- Valid path: `pos1 <= old_size && pos2 <= str.size()`.
- Calls `s.replace(pos1, n1, str, pos2, n2)`.
- Checks libc++ string invariants with `LIBCPP_ASSERT(s.__invariants())`.
- Checks exact output with `assert(s == expected)`.
- Computes erased length as `min(n1, old_size - pos1)`.
- Computes inserted length as `min(n2, str.size() - pos2)`.
- Verifies final size as `old_size - xlen + rlen`.
- Checks address-sanitizer string annotations with `is_string_asan_correct(s)`.

The invalid path is compiled only when exceptions are enabled and not during constant evaluation. It calls the same overload and expects `std::out_of_range`, then confirms the failing precondition was `pos1 > old_size || pos2 > str.size()` and that `s` remained unchanged.

`test_npos(...)` mirrors this structure but calls `s.replace(pos1, n1, str, pos2)` and uses `min(S::npos, str.size() - pos2)` for inserted length. Unlike `test(...)`, this helper does not call `is_string_asan_correct(s)` after a successful replacement in the visible chunk.

Each `testN()` function is a linear sequence of `test(...)` calls followed by `return true;`. There is no loop or data table in source; the matrix is expanded as individual assertions.

## Test Matrix Visible In This Chunk

The case matrix exercises destination strings of several sizes:

- Empty destination `S("")` in `test0` through early `test2`.
- Short destination `S("abcde")` across `test2` through `test19`.
- Medium destination `S("abcdefghij")` across `test20` through `test36`.
- Long destination `S("abcdefghijklmnopqrst")` begins in `test37` at the end of the chunk.

The source/replacement strings include:

- Empty source `S("")`.
- Short source `S("12345")`.
- Medium source `S("1234567890")`.
- Long source `S("12345678901234567890")`.

The matrix varies:

- Destination position `pos1`, including start, middle, end, and one-past-end invalid values.
- Destination erase count `n1`, including zero insertion-only cases, in-range deletion, and oversized deletion counts that should clamp to the remaining destination length.
- Source position `pos2`, including start, middle, end, and invalid one-past-source-size values.
- Source count `n2`, including zero insertion, exact remaining range, and oversized values that should clamp to the source suffix.

Expected strings encode the exact result of erasing `min(n1, old_size - pos1)` destination characters and inserting the source substring `[pos2, pos2 + min(n2, str.size() - pos2))`. Expected value `S("can't happen")` is used for cases that should not compare results because the helper should take the exception path.

## State

The only mutable state in the helper is local:

- `s`, the destination string under test, passed by value and mutated by `replace`.
- `s0`, a pre-call copy used to confirm the strong no-change behavior for out-of-range failures.
- `old_size`, `xlen`, and `rlen`, used to verify the postcondition for resulting size.

There is no global mutable state in this chunk. The test state is intentionally reset per call because both destination and source strings are passed by value.

## Dependencies

Standard-library dependencies:

- `<string>` for `std::basic_string` and the tested API.
- `<stdexcept>` for `std::out_of_range`.
- `<algorithm>` for `std::min`.
- `<cassert>` for `assert`.

libc++ test-suite dependencies:

- `test_macros.h` provides `TEST_CONSTEXPR_CXX20`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, `TEST_STD_VER`, and `LIBCPP_ASSERT`.
- `min_allocator.h` provides allocator types used later in the file, including `min_allocator` and `safe_allocator`.
- `asan_testing.h` provides `is_string_asan_correct`.

The test has an `UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME` lit annotation. That is test-runner metadata, not C++ control flow.

## Risks And Edge Cases

- The file is highly repetitive and generated-style. A single wrong expected string can be hard to detect by visual inspection because nearby cases differ only by one numeric parameter.
- The chunk boundary splits `test37()`. A merged report must not treat `test37()` as complete based only on this chunk.
- `test_npos(...)` is defined here but its call sites are outside this chunk. Any per-file conclusion about default-`npos` coverage must include later chunks.
- The exception path is intentionally skipped during constant evaluation via `!TEST_IS_CONSTANT_EVALUATED`; constexpr validation can cover successful cases but cannot rely on runtime exception checks.
- The valid/invalid split uses the standard precondition for out-of-range on `pos1` and `pos2`. Oversized `n1` and `n2` are not invalid and are expected to clamp.
- `LIBCPP_ASSERT(s.__invariants())` is libc++-specific and will not be portable to non-libc++ string implementations.
- `is_string_asan_correct(s)` is only checked by `test(...)`, not by the visible `test_npos(...)` helper. If the rest of the file relies on `test_npos`, ASan annotation coverage differs between overload forms.

## Unresolved Cross-Chunk References

- Lines after 4024 complete `test37()` and define `test38()` through `test55()`.
- Later chunks contain the `template <class S> TEST_CONSTEXPR_CXX20 void test()` driver that calls all `test0` through `test55` functions and performs C++20 `static_assert` checks.
- Later chunks contain `main`, which instantiates the test suite for `std::string`, `std::basic_string<char, std::char_traits<char>, min_allocator<char>>`, and `std::basic_string<char, std::char_traits<char>, safe_allocator<char>>`.
- Later chunks contain the actual `test_npos(...)` call matrix, so default-argument behavior is only partially visible from this chunk.


### chunk_d3dabc3f21f7_0002 lines 4025-6108

# Chunk Research: chunk_d3dabc3f21f7_0002

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_replace/size_size_string_size_size.pass.cpp`
Line range: 4025-6108

## Scope

This chunk is the final slice of a libc++ conformance test for `std::basic_string::replace(size_type pos1, size_type n1, const basic_string& str, size_type pos2, size_type n2)`, plus the C++14 defaulted-`npos` overload through `test_npos`. The range begins inside `test37<S>()`, contains the complete `test38<S>()` through `test55<S>()` matrix blocks, then includes the template driver `test<S>()` and `main`.

The visible test matrix concentrates on a 20-character destination string, `S("abcdefghijklmnopqrst")`, exercising replacement/insertion/erasure at the beginning, middle, near end, end, and out-of-range position. It also contains the tail of a shorter `test_npos` matrix using `S("abcdefghij")`. This is generated-style test code: most lines are data-like calls into helpers defined before the chunk, not independent algorithms.

## APIs And Entry Points

- `test37<S>()` is partially visible from line 4025 and completes at line 4114. The visible tail checks replacement at `pos1 == 0` with `n1 == 0` and `n1 == 1` for source strings of length 5, 10, and 20.
- `test38<S>()` through `test54<S>()` are `TEST_CONSTEXPR_CXX20 bool` template functions that each call `test(...)` repeatedly and return `true`. They cover the bulk of the 20-character destination-string matrix.
- `test55<S>()` uses `test_npos(...)` for the overload where the fifth argument is `pos2` and `n2` defaults to `npos`.
- `test<S>()` is the per-string-type driver. It calls `test0<S>()` through `test55<S>()` at runtime, and under `TEST_STD_VER > 17` repeats the same checks as `static_assert(...)` to verify C++20 constexpr behavior.
- `main` runs `test<std::string>()`, and for C++11 and later also runs `test` with `min_allocator<char>` and `safe_allocator<char>` specializations.

The actual assertion APIs are outside this chunk: `test(...)` validates the explicit-`n2` overload, and `test_npos(...)` validates the default-`npos` overload.

## Control Flow

Each `testNN<S>()` function is linear. It constructs temporary `S` objects from string literals, calls the helper, and returns `true`. There are no loops, branches, local mutable state, or exception handling inside the visible matrix functions.

The matrix varies these replacement dimensions:

- Destination string: mostly `abcdefghijklmnopqrst`, with the `test55` tail using `abcdefghij`.
- Destination position `pos1`: visible coverage includes `0`, `1`, `10`, `19`, `20`, and invalid `21` for the 20-character string.
- Destination count `n1`: visible coverage includes insertion-only cases (`0`), single-character erase/replace (`1`), multi-character erase/replace (`10`, `18`, `19`, `20`), and overlong erase counts near the end (`2` when `pos1 == 19`, `1` when `pos1 == 20`).
- Source string: `""`, `"12345"`, `"1234567890"`, and `"12345678901234567890"`.
- Source position `pos2`: valid boundary and interior values such as `0`, `1`, `2`, `4`, `5`, `9`, `10`, `19`, `20`, plus invalid values such as `6`, `11`, and `21` depending on source length.
- Source count `n2`: values at zero, below remaining source length, exactly remaining source length, and beyond remaining source length, confirming truncation to `str.size() - pos2`.

The expected strings encode the standard behavior: erase `min(n1, old_size - pos1)` characters from the destination and insert `min(n2, str.size() - pos2)` characters from the source. Expected `S("can't happen")` values mark cases where `pos1 > s.size()` or `pos2 > str.size()` should throw before comparing against the expected value.

The driver flow is also linear. `test<S>()` invokes all 56 `testNN` functions, then optionally static-asserts all 56 return values. `main` instantiates that driver for the configured string and allocator types.

## State And Data Effects

The visible chunk has no persistent state. All state is contained in temporary `S` objects passed by value to `test(...)` or `test_npos(...)`.

Observable effects occur inside the helpers defined before this range. From the visible calls and the helper context, each valid case mutates a local string with `s.replace(...)`, checks equality with the expected string, and participates in runtime or constexpr assertions. Invalid-position cases are expected to preserve the original local string after an `std::out_of_range` exception in non-constant-evaluated builds with exceptions enabled.

The `test<S>()` static assertions make these test functions part of compile-time evaluation for C++20 and later. This means any visible `testNN<S>()` body must remain `constexpr`-friendly: no non-constexpr-only side effects, dynamic test framework state, or runtime-only constructs can be introduced there.

## Dependencies

- Standard library dependencies, included before this chunk, are `<string>`, `<stdexcept>`, `<algorithm>`, and `<cassert>`.
- libc++ test infrastructure dependencies include `test_macros.h`, `min_allocator.h`, and `asan_testing.h`.
- The visible code depends on `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, and allocator templates `min_allocator` and `safe_allocator`.
- The helpers outside this chunk use `LIBCPP_ASSERT`, `is_string_asan_correct`, `TEST_HAS_NO_EXCEPTIONS`, and `TEST_IS_CONSTANT_EVALUATED`.
- The test assumes the libc++ extension/test hook `s.__invariants()` is available for the string type configurations used here.
- Earlier `test0<S>()` through `test36<S>()` are referenced by the visible driver but defined outside this range.

## Risks And Invariants

- The matrix is intentionally exhaustive-looking and position-sensitive. Editing a single expected literal can silently change which edge case is covered, especially where overlong `n1` or `n2` is supposed to clamp rather than fail.
- `S("can't happen")` is a sentinel, not an expected post-replace value. It is safe only when the helper avoids equality checks for invalid `pos1` or `pos2` and instead checks exception behavior.
- Validity boundaries differ for destination and source positions. `pos == size()` is valid, while `pos > size()` is invalid; many visible cases specifically test `20` versus `21` for a 20-character string and `10` versus `11` for a 10-character source.
- Empty-source cases with `pos2 == 1` are invalid because `pos2 > str.size()`, while empty-source cases with `pos2 == 0` are valid even if `n2` is nonzero. This boundary is visible throughout the matrix.
- End-position replacement cases such as `pos1 == 20, n1 == 1` are effectively append operations, because `min(n1, old_size - pos1)` erases zero characters.
- The runtime and constexpr paths must stay aligned. Any helper or matrix change that is runtime-valid but not usable in constant evaluation would break the `TEST_STD_VER > 17` `static_assert` block.
- The test is allocator-sensitive through `min_allocator` and `safe_allocator`; assumptions about storage layout, SSO, or allocator behavior in expected strings would make the test less portable.

## Unresolved Cross-Chunk References

- The chunk starts inside `test37<S>()`; the first part of that function, including its signature and early cases for `pos1 == 0, n1 == 0`, is outside the requested range.
- `test(...)` and `test_npos(...)` are defined before this chunk. Their exact assertion logic, exception handling, invariant checks, and ASan validation are inferred from surrounding context but not part of the requested line range.
- `test0<S>()` through `test36<S>()` are called by the visible `test<S>()` driver and by the C++20 static-assert block, but their matrix coverage is outside this chunk.
- The file-level test annotations, includes, and standard wording comment are before this range.
- The behavior of `min_allocator`, `safe_allocator`, `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, and libc++ assertion/test macros is defined in external test-support headers.

