# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_replace/size_size_T_size_size.pass.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9f2d7a6094bb_0001: lines 1-3976
- chunk_c6293cec5c64_0002: lines 3977-6288

## Synthesized Findings

### chunk_9f2d7a6094bb_0001 lines 1-3976

# Chunk Research: chunk_9f2d7a6094bb_0001

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_replace/size_size_T_size_size.pass.cpp`

Line range: 1-3976

## Scope

This chunk is the opening portion of a libc++ conformance test for `std::basic_string::replace(size_type pos1, size_type n1, const T& t, size_type pos2, size_type n = npos)`, with the effective `T` intended to be string-view-like. It contains the test metadata and includes, two reusable templated assertion helpers, complete generated-style test functions `test0` through `test35`, and the beginning of `test36`. The chunk ends in the middle of `test36`, so full function completion and all top-level invocation logic are outside this range.

## APIs and Local Interfaces

- `test<S, SV>(S s, S::size_type pos1, S::size_type n1, SV sv, S::size_type pos2, S::size_type n2, S expected)` is the main local test helper. It verifies the five-argument replacement overload that supplies an explicit source count `n2`.
- `test_npos<S, SV>(S s, S::size_type pos1, S::size_type n1, SV sv, S::size_type pos2, S expected)` is a parallel helper for the overload where the source count argument is omitted and therefore defaults to `npos`. This helper is defined in this chunk but not visibly used in lines 1-3976.
- `test0<S, SV>()` through `test35<S, SV>()` are complete `TEST_CONSTEXPR_CXX20 bool` case-bucket functions. Each returns `true` after making many `test(...)` calls.
- `test36<S, SV>()` starts at line 3913 and is incomplete within this chunk. Lines 3914-3976 continue the same case matrix, mostly covering `S("abcdefghij")` with `pos1` values at or beyond the source string end.

The local helper APIs are templates over `S` and `SV`. The static assertions require that `S` and `SV` are not the same type and that their `size_type` widths match. This is consistent with the file comment that the test is mostly exercising string-view conversion behavior rather than replacing from another `basic_string`.

## Control Flow

The `test` helper is the main control-flow hub:

1. Copy the input string to `s0` and record `old_size`.
2. If both replacement position `pos1` and source-view position `pos2` are in range, call `s.replace(pos1, n1, sv, pos2, n2)`.
3. After a valid replacement, assert libc++ internal string invariants, exact equality with `expected`, the expected size formula, and ASan string annotations via `is_string_asan_correct(s)`.
4. If either position is out of range and exceptions are enabled at runtime, call `replace` expecting `std::out_of_range`, then assert that the string is unchanged.

The `test_npos` helper follows the same branch structure but calls `s.replace(pos1, n1, sv, pos2)` and computes the inserted range length as `min(S::npos, sv.size() - pos2)`, effectively consuming to the end of the source view.

The `test0`-`test35` functions are flat deterministic sequences with no loops or mutation besides the mutation performed inside each helper call. The case matrix proceeds through combinations of:

- destination strings `""`, `"abcde"`, and `"abcdefghij"`;
- destination replacement positions including `0`, interior positions such as `1`, end positions such as `5` and `10`, and out-of-range positions such as `1` for an empty string, `6` for `"abcde"`, and `11` for `"abcdefghij"`;
- destination erase counts including `0`, small values, exact/end-reaching values, and counts larger than the remaining destination length;
- source views `""`, `"12345"`, `"1234567890"`, and `"12345678901234567890"`;
- source positions from valid starts and ends through one-past-invalid sentinel values;
- source counts from `0` through values exceeding the available source suffix.

Expected strings named `"can't happen"` appear only in cases where the helper should take the exception path and never compare `s` to `expected`; this chunk relies on the helper's range guard to prevent those sentinel expected values from being observed on valid paths.

## State and Invariants

There is no shared global state in this chunk. State is local to each helper invocation:

- `s` is passed by value, mutated by `replace`, and checked against `expected`.
- `s0` preserves the original string for strong exception/no-modification checks.
- `old_size`, `xlen`, and `rlen` model the standard replacement length behavior.

The important invariants checked are:

- `replace` should preserve libc++ `basic_string` internal invariants after successful mutation.
- the resulting string content must match the hand-authored expected literal;
- the resulting size must equal `old_size - min(n1, old_size - pos1) + min(n2, sv.size() - pos2)`;
- for the explicit-count helper, libc++ ASan string annotations must remain correct;
- invalid `pos1` or `pos2` must throw `std::out_of_range` without modifying the destination string, when runtime exceptions are available.

The helpers are marked `TEST_CONSTEXPR_CXX20`, but exception-path testing is guarded with `!TEST_IS_CONSTANT_EVALUATED`, so compile-time evaluation covers only non-throwing valid cases.

## Dependencies

This chunk depends on standard headers:

- `<string>` for `std::basic_string` and the tested member API;
- `<stdexcept>` for `std::out_of_range`;
- `<algorithm>` for `std::min`;
- `<cassert>` for `assert`.

It also depends on libc++ test support:

- `test_macros.h` for `TEST_CONSTEXPR_CXX20`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, and related portability macros;
- `min_allocator.h`, included here for allocator-type instantiations that are likely invoked later in the file;
- `asan_testing.h` for `is_string_asan_correct`;
- `LIBCPP_ASSERT`, including access to the libc++ extension `s.__invariants()`.

The file-level `UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME` directive is visible in this chunk and affects test-suite scheduling rather than in-program control flow.

## Risks and Edge Cases

- The chunk is dominated by hand-expanded case data. The main maintenance risk is a single incorrect expected literal, especially in cases where `n1` or `n2` exceed the available suffix and are clipped by the standard semantics.
- The sentinel expected value `"can't happen"` is safe only if the helper correctly routes every invalid-position case into the exception branch. If exceptions are disabled, those invalid cases are effectively skipped rather than tested.
- `test_npos` lacks the explicit `is_string_asan_correct(s)` check that `test` performs after successful mutation. If later chunks use `test_npos`, ASan annotation coverage for the default-count overload may be weaker in this file.
- The helpers assume `sizeof(S::size_type) == sizeof(SV::size_type)`, which is true for intended string/string_view pairings but constrains any future custom `SV` test type.
- The test calls `s.__invariants()`, a libc++ internal extension. This is appropriate in libc++ tests but makes the file non-portable outside the libc++ test harness.
- The chunk boundary splits `test36`, so any analysis of whether the `"abcdefghij"` out-of-range matrix is complete requires the next chunk.

## Unresolved Cross-Chunk References

- `test36` begins in this chunk but its closing body and `return true` are outside the requested line range.
- Later test bucket functions `test37` and beyond, the driver function that instantiates `S`/`SV`, and `main` are outside this chunk. The exact type combinations for `std::string`, allocator variants, and string-view types must be resolved from later chunks.
- `test_npos` is defined here but no call is visible in lines 1-3976. Its usage, if any, must be confirmed in later chunks.
- The final compile-time/runtime assertion strategy, including any `static_assert` use of these `TEST_CONSTEXPR_CXX20` functions, is outside this chunk.


### chunk_c6293cec5c64_0002 lines 3977-6288

# Chunk Research: chunk_c6293cec5c64_0002

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_replace/size_size_T_size_size.pass.cpp`
Line range: 3977-6288

## Scope

This chunk is the second and final large slice of a libc++ conformance test for:

`basic_string& replace(size_type pos1, size_type n1, const T& t, size_type pos2, size_type n = npos)`

The file-level comment says the test is mostly exercising `string_view` as the `T` argument. The visible range starts inside the tail of `test36<S, SV>()`, then contains all of `test37<S, SV>()` through `test55<S, SV>()`, an additional non-template overload-resolution probe `test56()`, the allocator/type driver template `test<CharT, Alloc>()`, and `main`.

The dominant content is a mechanically generated table of `test(...)` and `test_npos(...)` calls. These calls cover replacement of `std::basic_string` contents from string-view-like sources with source lengths 0, 5, 10, and 20, destination strings of length 10 or 20, valid and invalid destination/source positions, zero-length insertion, partial erasure, full erasure, suffix replacement, and out-of-range paths.

## APIs And Test Surface

- The source API under test is the C++17 string-view-compatible `std::basic_string::replace(pos1, n1, t, pos2, n2)` overload, constexpr since C++20.
- Visible test functions are `TEST_CONSTEXPR_CXX20 bool` helpers:
  - Lines 3977-4016 finish `test36<S, SV>()`, whose visible tail checks only invalid destination position `pos1 == 11` for `S("abcdefghij")`, a length-10 string.
  - Lines 4018-6103 define `test37<S, SV>()` through `test54<S, SV>()`, covering `S("abcdefghijklmnopqrst")` with destination positions `0`, `1`, `10`, `19`, `20`, and invalid `21`, and replacement counts around important edges.
  - Lines 6105-6122 define `test55<S, SV>()`, using `test_npos(...)` to exercise the overload where the final `n` argument is omitted and therefore defaults to `npos`.
  - Lines 6124-6157 define `test56()`, a direct `std::string`/`std::string_view` overload-selection test using string literals, a string view, and a mutable `char[]`.
  - Lines 6159-6278 define `test<CharT, Alloc>()`, the visible dispatcher for the generated matrix.
  - Lines 6280-6288 define `main`.
- The chunk contributes roughly 1,770 visible calls into the shared `test(...)`/`test_npos(...)` validators, plus six direct `s.replace(...)` calls in `test56()`.
- The visible generated matrix uses `S` for `std::basic_string<CharT, char_traits<CharT>, Alloc<CharT>>` and `SV` for `std::basic_string_view<CharT, char_traits<CharT>>`.

The main destination matrix in this chunk is:

- `test37`: length-20 destination, `pos1=0`, `n1=0` and `1`.
- `test38`: `pos1=0`, `n1=1` and `10`.
- `test39`: `pos1=0`, `n1=10`, `19`, and `20`.
- `test40`: `pos1=0`, `n1=20` and invalid-still-tested count `21`.
- `test41`: `pos1=0,n1=21` and `pos1=1,n1=0`.
- `test42`-`test45`: `pos1=1` with `n1=0`, `1`, `9`, `18`, `19`, and `20`, then the start of `pos1=10,n1=0`.
- `test46`-`test50`: `pos1=10` with `n1=0`, `1`, `5`, `9`, `10`, and `11`, then the start of `pos1=19,n1=0`.
- `test51`-`test52`: `pos1=19` with `n1=0`, `1`, and `2`, plus `pos1=20,n1=0`.
- `test53`-`test54`: `pos1=20` with `n1=0` and `1`, then invalid `pos1=21,n1=0`.
- `test55`: length-10 destination, `pos1=9`, `n1=1` and `2`, with omitted `n2`/`npos` source length behavior.

For source strings, most visible `test(...)` groups exercise `SV("")`, `SV("12345")`, `SV("1234567890")`, and `SV("12345678901234567890")`. Source positions include exact end positions and one-past-end invalid positions, such as `pos2=5/6` for a 5-character view, `10/11` for a 10-character view, and `20/21` for a 20-character view. Counts include zero, exact remaining length, and oversized values; expected strings show truncation to the available source suffix.

## Control Flow

The per-case functions have no loops or local branching in this chunk. Each `testNN<S, SV>()` function is a straight-line list of calls followed by `return true`.

The real branch behavior is in the shared validators defined before this chunk:

1. A temporary destination string `s` and source view `sv` are passed to `test(...)` or `test_npos(...)`.
2. If `pos1 <= s.size()` and `pos2 <= sv.size()`, the helper calls `s.replace(...)`.
3. The helper checks string invariants, equality with the expected result, and the resulting size formula.
4. If either position is out of range and exceptions are enabled at runtime, the helper expects `std::out_of_range` and verifies that the original string is unchanged.
5. In constant evaluation, exception-path checks are skipped through `!TEST_IS_CONSTANT_EVALUATED`.

The visible dispatcher `test<CharT, Alloc>()` calls `test0<S, SV>()` through `test55<S, SV>()` at runtime. For `TEST_STD_VER > 17`, it also repeats `static_assert(test0<S, SV>())` through `static_assert(test55<S, SV>())`, validating the same matrix in C++20 constant evaluation.

`main` runs `test<char, std::allocator>()` unconditionally. When `TEST_STD_VER >= 11`, it also runs `test<char, min_allocator>()` and `test<char, safe_allocator>()`, expanding the same behavioral matrix across allocator implementations.

## State And Data Effects

- The generated test calls do not mutate global state. Each case constructs local `S` and `SV` values, and mutation is limited to the destination string inside the shared helper.
- Valid cases check the replace formula:
  - erased length is `min(n1, old_size - pos1)`;
  - replacement length is `min(n2, sv.size() - pos2)`, or `sv.size() - pos2` for the omitted-`n2`/`npos` helper;
  - final size is `old_size - erased_length + replacement_length`.
- Expected strings in the matrix encode important edge behavior:
  - `n1 == 0` is insertion at `pos1`.
  - `pos1 == size()` appends replacement text.
  - `n1` greater than the remaining destination length erases only through the end.
  - `n2` greater than the remaining source-view length copies only the available suffix.
  - `pos2 == sv.size()` is valid and inserts/copies an empty source suffix.
  - `pos2 > sv.size()` is invalid and uses expected text `"can't happen"` as a sentinel because the helper should take the exception branch instead of comparing that string.
- `test56()` resets `s` to `s0` before each direct replacement. It verifies overload selection for four-argument and five-argument `replace` calls involving string literals, `std::string_view`, and `char[]`.

## Dependencies

- Earlier lines define the shared `test(...)` and `test_npos(...)` validators that this chunk relies on. They provide the actual assertions, exception checks, string-invariant checks, ASan string checks, and size validation.
- Standard-library dependencies include `<string>`, `<stdexcept>`, `<algorithm>`, and `<cassert>`.
- libc++ test infrastructure dependencies include `test_macros.h`, `min_allocator.h`, and `asan_testing.h`.
- Macro dependencies include `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, and `LIBCPP_ASSERT`.
- The test depends on libc++ internals in assertion-enabled modes through `s.__invariants()` and `is_string_asan_correct(s)`, both used in the earlier shared helper.
- Allocator-dependent coverage depends on `std::allocator`, `min_allocator`, and `safe_allocator`; only `char` instantiations are visible in `main`.

## Risks And Invariants

- This is a generated-style exhaustive matrix. The key invariant is consistency between each argument tuple and its expected string. A single wrong expected string can hide or falsely report a library regression.
- Boundary positions are the most important semantic risk: `pos1 == size()` and `pos2 == sv.size()` are valid, while `pos1 > size()` and `pos2 > sv.size()` must throw `std::out_of_range` at runtime.
- The `"can't happen"` sentinel is not an expected replace result for valid calls. It marks cases where the helper should not compare output because the call should be rejected before mutation.
- The chunk starts inside `test36`, so a chunk-local reader sees only the final invalid-position tail of that function. The earlier valid and invalid cases for `test36` are outside this range.
- `test56()` is defined in this chunk but is not called by `test<CharT, Alloc>()`, not included in the C++20 `static_assert` block, and not called directly by `main` in the visible code. If no earlier/later preprocessor mechanism invokes it, its overload-resolution assertions are dormant.
- `test56()` intentionally documents overload resolution differences:
  - `s.replace(0, 4, "CDEF", 0)` and `s.replace(0, 4, arr, 0)` call the `const char*` plus length overload and therefore erase to an empty string.
  - The five-argument string literal/array calls with `std::string::npos` force construction of a string-like `T` argument and preserve the full source text.
  - `std::string_view` calls use the string-view-compatible `T` overload.
- Exception-path coverage is runtime-only. During constant evaluation, the helper avoids executing throwing calls, so invalid-position constexpr coverage is limited by `TEST_IS_CONSTANT_EVALUATED`.
- The generated test driver covers only `char`; behavior for other character types would need separate instantiation if required by a broader audit.

## Unresolved Cross-Chunk References

- Lines before 3977 contain the file header, includes, shared helper definitions, and the complete `test0` through most of `test36` matrix. They are required to understand the full matrix generation pattern and the assertions behind every visible `test(...)` call.
- The requested range begins at line 3977, inside `test36<S, SV>()`; the opening template/function declaration and earlier `test36` cases are outside this chunk.
- The `test0` through `test35` functions are called by the visible dispatcher but are defined entirely outside this chunk.
- The shared helper behavior around `LIBCPP_ASSERT(s.__invariants())`, `is_string_asan_correct(s)`, and exception preservation is only visible in the earlier chunk.
- No source lines follow 6288; this chunk includes the file-level dispatcher and `main`, so the only unresolved references are backward references to earlier helpers and test cases.

