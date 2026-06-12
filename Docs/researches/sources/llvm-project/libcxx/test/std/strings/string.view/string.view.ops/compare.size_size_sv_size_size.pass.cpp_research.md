# Research: sources/llvm-project/libcxx/test/std/strings/string.view/string.view.ops/compare.size_size_sv_size_size.pass.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_eaa1e6d82214_0001: lines 1-5044
- chunk_145f5dbb8932_0002: lines 5045-5796

## Synthesized Findings

### chunk_eaa1e6d82214_0001 lines 1-5044

# Chunk Research: chunk_eaa1e6d82214_0001

Source path: `sources/llvm-project/libcxx/test/std/strings/string.view/string.view.ops/compare.size_size_sv_size_size.pass.cpp`
Line range: 1-5044

## Scope

This chunk contains the file header, lit/test metadata, shared comparison helpers, and the first 4,845 generated runtime test invocations for `std::basic_string_view<CharT>::compare(size_type pos1, size_type n1, basic_string_view str, size_type pos2, size_type n2) const`. The covered runtime cases are all instantiated through narrow string literals, so within this chunk the actual `CharT` exercised by the generated matrix is `char`.

The chunk ends in the middle of `void test48()`: line 5044 is a `test(...)` call for comparing the `"abcdefghijklmnopqrst"` substring starting at `(pos1=10, n1=9)` with `"abcdefghij"` starting at `(pos2=1, n2=4)`. The rest of `test48()`, later generated test functions, `main`, wider character coverage, and constexpr/static assertion coverage are outside this chunk.

## APIs and Local Helpers

- The file is a libc++ conformance test for `<string_view>` and documents the target member API in comments at lines 11-14.
- The lit directive at line 9 marks the test unsupported for non-libc++ standard libraries in C++03, C++11, and C++14 modes. The tested overload is effectively a libc++-specific/availability-sensitive conformance surface for this test configuration.
- Standard library dependencies in this chunk are:
  - `<string_view>` for `std::basic_string_view`.
  - `<cassert>` for `assert`.
  - `<stdexcept>` for `std::out_of_range` when exceptions are enabled.
- Local test infrastructure dependencies are:
  - `"test_macros.h"` for feature macros such as `TEST_HAS_NO_EXCEPTIONS`.
  - `"constexpr_char_traits.h"`, included in this chunk but not used until later lines outside the requested range.
- `int sign(int x)` at line 23 normalizes a comparison result into `-1`, `0`, or `1`. This is intentional because `basic_string_view::compare` only specifies result sign, not exact magnitude.
- Template helper `test1(std::basic_string_view<CharT> sv1, size_t pos1, size_t n1, std::basic_string_view<CharT> sv2, size_t pos2, size_t n2, int expected)` performs the actual API call.
  - With exceptions disabled, it only calls `sv1.compare(...)` if both positions are in range.
  - With exceptions enabled, it calls `sv1.compare(...)` inside a `try`, verifies the normalized sign, and asserts that no exception occurred unless both positions were in range. It catches `std::out_of_range` and asserts that at least one supplied position was out of range.
- Template helper `test(const CharT* s1, size_t pos1, size_t n1, const CharT* s2, size_t pos2, size_t n2, int expected)` constructs two `std::basic_string_view<CharT>` values from null-terminated string literals and delegates to the template `test1`.
- There is a naming collision by overload, not by linkage conflict: `test1` is both a function template helper at line 26 and a generated no-argument runtime test function beginning at line 158. Calls from `test(...)` resolve to the template because of the argument list; `main` later resolves `test1()` to the no-argument function.

## Control Flow

- Lines 1-54 define all helper behavior used by this chunk.
- Lines 55-4997 define complete generated runtime functions `test0()` through `test47()`.
- Line 4999 begins `test48()`, but only lines 4999-5044 are in this chunk.
- Each generated runtime function is a straight-line list of calls to `test(...)`. There are no loops, mutable local variables, early returns, or branch decisions in the generated matrix itself.
- The only branches in the covered code are inside `test1(...)` and are controlled by:
  - Compile-time macro `TEST_HAS_NO_EXCEPTIONS`.
  - Runtime out-of-range behavior of `basic_string_view::compare`.
- The intended whole-file flow, visible by unresolved references but not completed in this chunk, is that a later `main` calls all generated `testN()` functions. Within this chunk the generated test functions are defined but not invoked.

## Test Matrix Covered

The generated calls repeatedly vary:

- First source string `s1`: visible covered values include `""`, `"abcde"`, `"abcdefghij"`, and `"abcdefghijklmnopqrst"`.
- First slice inputs: `pos1` values include boundary and out-of-range-adjacent values such as `0`, `1`, `2`, `4`, `5`, `6`, `9`, `10`, `19`, `20`, and `21`, with `n1` values including `0`, small sizes, exact remaining lengths, and lengths exceeding the remaining string.
- Second source string `s2`: visible covered values include the same family of empty, 5-character, 10-character, and 20-character literals.
- Second slice inputs: `pos2` and `n2` similarly exercise start, middle, end, one-past-end, and beyond-end patterns.
- Expected values encode the raw intuitive lexicographic difference or length difference in many cases, but the helper only compares signs. Exact magnitudes therefore serve as readable test-generation evidence rather than strict API requirements.

Important semantic categories covered in this chunk:

- Empty substring versus empty substring: expected sign `0`.
- Empty substring versus non-empty substring: expected negative sign when both positions are valid and `n2` selects at least one character.
- Non-empty substring versus empty substring: expected positive sign when `pos1` is valid and selected substring is non-empty.
- Equal substrings with equal effective lengths: expected sign `0`.
- Equal prefix with different effective lengths: expected sign follows the shorter/longer relationship.
- Differing first character: expected sign follows character ordering for the first mismatching `CharT`.
- Requested lengths exceeding remaining string length: effective comparison is bounded by each view's available suffix.
- One-past-end positions: valid for creating empty suffixes.
- Positions greater than `.size()`: expected to throw `std::out_of_range` when exceptions are enabled, or to be skipped by the helper when exceptions are disabled.

## State and Data

- The chunk has no global mutable state.
- All data is compile-time string literal input passed into generated test calls.
- The helper-created `std::basic_string_view` values are non-owning views over string literals, with lifetime safely extending for the duration of every call.
- Assertions are the only side effect.
- Exception behavior is observed but not stored.
- The test matrix is encoded directly in source instead of computed at runtime. This makes individual expected outcomes explicit but creates a large maintenance surface and makes chunk boundaries likely to split a logical test function.

## Dependencies and Assumptions

- The test depends on libc++'s test runner understanding `UNSUPPORTED:` comments.
- It assumes `assert` is active in the test configuration. If compiled with `NDEBUG`, the checks would be disabled.
- It assumes `std::basic_string_view(const CharT*)` computes length from null termination. All visible test literals contain no embedded nulls.
- It assumes `std::basic_string_view::compare(pos1, n1, sv2, pos2, n2)`:
  - Throws `std::out_of_range` when `pos1 > sv1.size()` or `pos2 > sv2.size()` in exception-enabled builds.
  - Truncates `n1` and `n2` to the remaining suffix length when positions are valid.
  - Returns an integer whose sign reflects lexicographic order.
- The chunk includes `constexpr_char_traits.h`, but that dependency is unresolved in this range because constexpr-specific assertions appear later.

## Risks and Edge Cases

- The generated file is oversized and repetitive. A wrong expected sign in any single call may be hard to notice in review because most lines differ only by numeric parameters.
- Since the helper normalizes signs, it will not catch a nonconforming implementation that returns the correct sign but an unusual magnitude. That matches the standard's contract but is worth noting for research consumers looking for exact return-value validation.
- Exception-disabled builds do not validate invalid-position cases; `test1` simply avoids calling `compare` when either position is out of range. Those lines document intended behavior for exception builds but provide no runtime assertion without exceptions.
- The line range ends mid-`test48()`. Any analysis of `test48()` from this chunk alone is incomplete, and call-count or case-coverage summaries must be merged with the following chunk.
- The helper name `test1` and generated function name `test1()` can be confusing for navigation and automated summaries, even though C++ overload resolution handles it correctly.
- The matrix in this chunk is narrow-character only. The source file may provide additional character-type coverage later, but this chunk alone should not be treated as proving wide, UTF-16, UTF-32, or constexpr behavior.

## Unresolved Cross-Chunk References

- `test48()` continues after line 5044 and must be merged with the next chunk to understand the full `(s1="abcdefghijklmnopqrst", pos1=10, n1=9)` case block.
- Generated functions `test49()` through `test54()` are outside this chunk.
- The `main` function that invokes `test0()` through `test54()` is outside this chunk, so this chunk only defines test functions.
- Additional ad hoc runtime tests for `char`, `wchar_t`, `char16_t`, and `char32_t` are outside this chunk.
- The included `constexpr_char_traits.h` and constexpr-specific `static_assert` coverage are outside this range.
- Whole-file pass/fail behavior depends on the later `main` calling all generated functions in order and returning `0`.


### chunk_145f5dbb8932_0002 lines 5045-5796

# Chunk Research: chunk_145f5dbb8932_0002

Source path: `sources/llvm-project/libcxx/test/std/strings/string.view/string.view.ops/compare.size_size_sv_size_size.pass.cpp`
Line range: 5045-5796

## Scope

This chunk is the final slice of a libc++ conformance test for `std::basic_string_view::compare(size_type pos1, size_type n1, basic_string_view str, size_type pos2, size_type n2) const`.

The range begins in the tail of `test48()`, continues through complete generated-style test groups `test49()` through `test54()`, and ends with `main()`. It consists almost entirely of calls to the file-local `test(...)` helper using `char` literals, followed by smaller coverage blocks for `char`, `wchar_t`, `char16_t`, `char32_t`, and a `constexpr_char_traits<char>` instantiation.

## APIs And Data Defined

The chunk defines these functions:

- `void test49()`
- `void test50()`
- `void test51()`
- `void test52()`
- `void test53()`
- `void test54()`
- `int main(int, char**)`

No new types, global variables, classes, or templates are defined in this range. All repeated checks use the earlier file-level helper:

- `test(const CharT* s1, std::size_t pos1, size_t n1, const CharT* s2, std::size_t pos2, size_t n2, int expected)`

Each generated row passes two string literals, substring start/count parameters for the left and right views, and an expected comparison result. The helper normalizes both actual and expected values through `sign(...)`, so the important contract is negative, zero, or positive ordering rather than exact magnitude.

The main tested API remains `std::basic_string_view<CharT>::compare(pos1, n1, sv2, pos2, n2)`. At the end of `main()`, the same semantic surface is also exercised for wide and Unicode character types when enabled by feature-test macros, and for `constexpr_char_traits<char>` in `static_assert`s when `TEST_STD_VER > 11`.

## Control Flow

The generated test groups have no branches of their own. They are flat sequences of `test(...)` calls.

Visible execution order:

1. Lines 5045-5100 finish `test48()` for left view `"abcdefghijklmnopqrst"` with `pos1 == 10` and `n1 == 9` or `10`.
2. `test49()` continues the `pos1 == 10` matrix for `n1 == 10` and starts `n1 == 11`.
3. `test50()` finishes `pos1 == 10, n1 == 11`, then covers `pos1 == 19, n1 == 0`.
4. `test51()` finishes `pos1 == 19, n1 == 0`, covers `pos1 == 19, n1 == 1`, and starts `pos1 == 19, n1 == 2`.
5. `test52()` finishes `pos1 == 19, n1 == 2`, then covers most of `pos1 == 20, n1 == 0`.
6. `test53()` finishes `pos1 == 20, n1 == 0`, then covers most of `pos1 == 20, n1 == 1`.
7. `test54()` finishes `pos1 == 20, n1 == 1`, then covers `pos1 == 21, n1 == 0`.
8. `main()` calls `test0()` through `test54()` in order, then runs compact extra blocks for multiple character types and `constexpr_char_traits`.

Exceptional control flow is not implemented in this chunk, but every `test(...)` call reaches earlier `test1(...)`, which catches `std::out_of_range` when exceptions are enabled and checks that it only occurs when either substring position is beyond the corresponding view size. With exceptions disabled, invalid-position cases are guarded out by the helper.

## State And Data Effects

The chunk has no persistent state effects. It allocates no storage beyond automatic temporaries inside earlier helpers, performs no I/O, and mutates no global state.

Its only effects are test assertions:

- Runtime calls ultimately assert that `sign(sv1.compare(pos1, n1, sv2, pos2, n2)) == sign(expected)` for valid positions.
- Runtime calls also assert that a non-throwing comparison only happened for positions at or before the relevant string-view sizes.
- Invalid positions such as right-side `pos2 == 21` for a 20-character string are expected to throw when exceptions are enabled.
- Compile-time assertions validate the same overload with a constexpr-capable traits type.

The input data is fixed string literal content:

- Main matrix: `"abcdefghijklmnopqrst"` compared with `""`, `"abcde"`, `"abcdefghij"`, and `"abcdefghijklmnopqrst"`.
- Compact extra blocks: `"abcde"` and `"ABCde"` cases across available character types.

## Dependencies

Visible dependencies from this chunk and earlier file context:

- `<string_view>` supplies `std::basic_string_view` and the `compare` overload under test.
- `<cassert>` supplies `assert`.
- `<stdexcept>` supplies `std::out_of_range` handling in the earlier helper.
- `test_macros.h` supplies `TEST_HAS_NO_EXCEPTIONS`, `TEST_HAS_NO_WIDE_CHARACTERS`, and `TEST_STD_VER`.
- `constexpr_char_traits.h` supplies `constexpr_char_traits<char>` used by the C++14-and-later constexpr block.
- Earlier functions `test0()` through `test48()` are required by `main()` but are outside or only partially inside this chunk.
- Earlier helper functions `sign(...)`, `test1(...)`, and `test(...)` define the assertion and exception behavior used by all rows in this chunk.

The file is marked unsupported for non-libc++ standard libraries in C++03, C++11, and C++14 configurations. That directive is outside this chunk but controls whether the test is expected to run in those modes.

## Risks And Invariants

- Boundary risk: the chunk starts in the middle of `test48()`. Lines 5045-5100 cannot be understood as an independent function body without the preceding opening of `test48()`.
- Generated-matrix risk: the test rows are highly repetitive and manually indistinguishable at a glance. A wrong numeric expected value, transposed `pos2`/`n2`, or dropped row could reduce edge-case coverage without causing compile errors.
- The expected values are compared by sign only. This intentionally avoids requiring a particular positive or negative magnitude from `compare`, but it also means exact result magnitudes in generated rows are documentation rather than enforced API behavior.
- The matrix relies on substring clamping semantics for `n1` and `n2`: counts larger than the remaining string length are valid and compare only the available suffix.
- Position values equal to `size()` are valid and produce empty substrings; values greater than `size()` are expected to throw under exception-enabled builds.
- `test54()` uses `pos1 == 21` against a 20-character left string. Because this is out of range, the helper accepts exceptions and therefore the expected comparison value is not meaningful for exception-enabled execution.
- Character-type blocks depend on feature macros. Wide-character, UTF-16, UTF-32, and constexpr-traits coverage can disappear in configurations where the macros exclude those sections.

## Unresolved Cross-Chunk References

- The definition and beginning of `test48()` are before line 5045. This chunk only contains its final rows and closing brace.
- The bulk of the generated comparison matrix, including `test0()` through most of `test48()`, is outside this chunk but is invoked by `main()`.
- Helper definitions for `sign`, `test1`, and `test` are outside the requested line range and control all assertion and exception behavior described here.
- File-level includes, libc++ test directives, and the signature comment for the API under test are outside the range.
- The source of the generated row matrix is not visible here; if these rows were generated from a script, that generator is outside this file/range.

