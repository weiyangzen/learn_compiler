# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_string_size_size.pass.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e90cc5a8f896_0001: lines 1-4725
- chunk_102d143f38fc_0002: lines 4726-6016

## Synthesized Findings

### chunk_e90cc5a8f896_0001 lines 1-4725

# Chunk Research: chunk_e90cc5a8f896_0001

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_string_size_size.pass.cpp`  
Line range: 1-4725

## Scope

This chunk is the opening and majority body of a libc++ conformance test for:

`basic_string::compare(size_type pos1, size_type n1, const basic_string& str, size_type pos2, size_type n2 = npos) const`

The covered range contains the LLVM license banner, libc++ test metadata, includes, helper templates, and a large generated table of test cases. It defines complete `test0<S>()` through `test42<S>()` functions and the beginning of `test43<S>()`. The chunk ends before `test43<S>()` returns and before the later aggregate runner and `main()`.

The chunk does not implement library behavior; it validates the standard-library API by constructing strings, calling `compare`, normalizing the returned sign, and asserting expected ordering or `std::out_of_range` behavior.

## APIs and Test Helpers

- `sign(int x)` normalizes a comparison result to `-1`, `0`, or `1`. The tests intentionally validate only ordering sign, not the exact integer magnitude returned by `basic_string::compare`.
- `template <class S> test(...)` is the primary helper for the six-argument compare overload. It accepts a source string `s`, `pos1`, `n1`, comparison string `str`, `pos2`, `n2`, and expected comparison indicator `x`.
- `template <class S> test_npos(...)` tests the five-argument overload where `n2` is omitted and defaults to `npos`. This helper is defined in this chunk but not called within lines 1-4725.
- `template <class S> bool test0()` through `test42()` are complete generated constexpr-capable test tables. Each returns `true` after running 100 straight-line `test(...)` calls.
- `template <class S> bool test43()` begins at line 4632. Lines 4632-4725 contain the first 94 `test(...)` calls for that function, but its final calls, `return true`, and closing brace are outside this chunk.

The helper templates require `S` to behave like `std::basic_string<char>`: constructible from string literals, exposing `size_type`, `size()`, and the target `compare(pos1, n1, str, pos2, n2)` overload. Later chunks instantiate this with `std::string` and a `min_allocator` string.

## Control Flow

The only branching in the executable helper logic is in `test(...)` and `test_npos(...)`:

- If `pos1 <= s.size()` and `pos2 <= str.size()`, the helper calls the relevant `compare` overload and asserts that `sign(compare_result) == sign(x)`.
- If either position is beyond the corresponding string size, the helper expects `std::out_of_range` when exceptions are enabled and the evaluation is not constant evaluation.
- In the exception path, reaching the call without an exception triggers `assert(false)`. Catching `std::out_of_range` confirms that at least one position was invalid.
- Invalid-position exception checks are skipped when `TEST_HAS_NO_EXCEPTIONS` is defined, and also skipped during constant evaluation through `TEST_IS_CONSTANT_EVALUATED`.

The generated `testN<S>()` functions have no loops or internal decisions. They execute a fixed sequence of `test(...)` calls and return `true`. The chunk covers 4394 direct calls to `test(...)`: 4300 from complete `test0` through `test42`, plus 94 from the partial `test43`.

## Test Matrix and State

The tests use temporary `S` objects constructed from the literals `""`, `"abcde"`, `"abcdefghij"`, and `"abcdefghijklmnopqrst"`, covering string lengths 0, 5, 10, and 20. The position and count arguments exercise:

- empty substrings and zero-length comparisons;
- `pos == size()` as a valid end-position case;
- `pos > size()` as an invalid-position case expected to throw outside constant evaluation;
- counts smaller than, equal to, and larger than the remaining substring length;
- lexicographic comparisons where ordering is determined by first differing character;
- prefix/equal-content comparisons where ordering is determined by effective substring length after count truncation.

There is no persistent mutable state. State is local to each helper call: temporary strings, size checks, the comparison result, and assertion outcomes. `TEST_CONSTEXPR_CXX20` marks the relevant helpers and test tables so later chunks can use them in `static_assert` when testing C++20 constexpr string behavior.

## Dependencies

Visible standard-library dependencies:

- `<string>` for `std::basic_string` and the compare overload under test.
- `<stdexcept>` for `std::out_of_range`.
- `<cassert>` for runtime assertions.

Visible libc++ test-suite dependencies:

- `test_macros.h` supplies `TEST_CONSTEXPR_CXX20`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, `TEST_IGNORE_NODISCARD`, and `TEST_STD_VER` used later in the file.
- `min_allocator.h` is included here but its allocator type is only instantiated in a later chunk.
- The `UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME` lit directive disables this test in a known unsupported configuration.

Behavioral dependencies:

- `compare` must clamp `n1` and `n2` to the remaining lengths after valid positions.
- `compare` must throw `std::out_of_range` when `pos1 > s.size()` or `pos2 > str.size()`.
- The test assumes ordinary `char_traits<char>` lexicographic ordering for lowercase ASCII literals.

## Risks and Edge Cases

- The file is a generated-looking straight-line matrix. Manual edits to individual expected values are high-risk because nearby cases differ only by one position, count, or expected sign.
- The test normalizes results with `sign`, so it validates ordering but not the exact magnitude returned by `compare`.
- Invalid-position coverage depends on exceptions and non-constant evaluation. Builds with exceptions disabled do not validate the throwing path.
- The chunk alone is not a complete translation unit: it ends inside `test43<S>()`, and the aggregate runner plus `main()` are outside the requested range.
- `test_npos(...)` is present but unused in this chunk, so its runtime and constexpr coverage must be confirmed in later lines.
- Position boundary cases are subtle: `pos == size()` is valid and yields an empty substring, while `pos > size()` should throw before comparing content.

## Unresolved Cross-Chunk References

- `test43<S>()` continues after line 4725. The final six calls, `return true`, and closing brace are in the next chunk.
- Later chunks define `test44<S>()` through `test55<S>()`, including the first visible calls to `test_npos(...)`.
- The aggregate `template <class S> void test()` that invokes all `testN` functions and the C++20 `static_assert` block are outside this range.
- `main()` is outside this chunk and is responsible for instantiating the templates for `std::string` and `std::basic_string<char, std::char_traits<char>, min_allocator<char>>`.
- Any final assessment of full-file coverage must combine this chunk with the later functions that complete the matrix and drive the test.


### chunk_102d143f38fc_0002 lines 4726-6016

# Chunk Research: chunk_102d143f38fc_0002

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_string_size_size.pass.cpp`
Line range: 4726-6016

## Scope

This chunk is the final portion of a libc++ conformance test for:

```cpp
int basic_string::compare(size_type pos1,
                          size_type n1,
                          const basic_string& str,
                          size_type pos2,
                          size_type n2 = npos) const;
```

The line range starts in the tail of `test43<S>()`, contains all of `test44<S>()` through `test55<S>()`, then contains the template dispatcher `test<S>()` and `main`. The visible test cases focus on comparing substrings of `"abcdefghijklmnopqrst"` around the right side of the source string: `pos1` values `1`, `10`, `19`, `20`, and `21`, with `n1` values that are zero, in range, clipped by the end of the string, or paired with out-of-range positions.

## APIs

The chunk uses the local test helper APIs declared earlier in the file:

- `test<S>(s, pos1, n1, str, pos2, n2, expected)`: invokes `s.compare(pos1, n1, str, pos2, n2)` when both positions are valid, normalizes the returned integer through `sign`, and asserts that its sign matches `expected`.
- `test_npos<S>(s, pos1, n1, str, pos2, expected)`: invokes the overload with omitted `n2`, relying on the default `npos` argument.
- `TEST_CONSTEXPR_CXX20`: marks the test functions as usable in C++20 constant evaluation.
- `TEST_STD_VER`: controls whether the compile-time `static_assert` pass is enabled and whether the `min_allocator` string instantiation is available.

Visible template functions:

- `test44<S>()`: completes the `pos1 == 1`/large-`n1` matrix, covering comparisons against `abcdefghij` and `abcdefghijklmnopqrst` and then starting `n1 == 19`.
- `test45<S>()`: finishes the `pos1 == 1, n1 == 19` matrix, covers `pos1 == 1, n1 == 20`, and starts zero-length source substring cases at `pos1 == 10, n1 == 0`.
- `test46<S>()`: finishes `pos1 == 10, n1 == 0` and starts one-character source substring cases at `pos1 == 10, n1 == 1`.
- `test47<S>()`: finishes `pos1 == 10, n1 == 1` and starts `pos1 == 10, n1 == 5`.
- `test48<S>()`: finishes `pos1 == 10, n1 == 5`, covers most of `pos1 == 10, n1 == 9`, and starts `pos1 == 10, n1 == 10`.
- `test49<S>()`: continues the `pos1 == 10` cases, especially `n1 == 10` and `n1 == 11`.
- `test50<S>()`: finishes `pos1 == 10, n1 == 11` and starts empty source substring cases at `pos1 == 19, n1 == 0`.
- `test51<S>()`: finishes `pos1 == 19, n1 == 0`, covers `pos1 == 19, n1 == 1`, and starts `pos1 == 19, n1 == 2`.
- `test52<S>()`: finishes `pos1 == 19, n1 == 2` and starts end-position empty substring cases at `pos1 == 20, n1 == 0`.
- `test53<S>()`: finishes `pos1 == 20, n1 == 0` and covers almost all `pos1 == 20, n1 == 1`. Since `pos1 == size()`, even `n1 == 1` yields an empty first substring.
- `test54<S>()`: finishes `pos1 == 20, n1 == 1` and covers the invalid-position matrix `pos1 == 21, n1 == 0`.
- `test55<S>()`: covers the omitted-`n2` overload through `test_npos`.
- `test<S>()`: calls every `test0<S>()` through `test55<S>()` at runtime and, in C++20 or later, through `static_assert`.
- `main`: instantiates the test suite for `std::string`, and for `std::basic_string<char, std::char_traits<char>, min_allocator<char>>` when compiling as C++11 or later.

## Control Flow

The per-case functions have intentionally flat control flow: each `testNN<S>()` is a sequence of independent `test` calls followed by `return true`. There are no loops or local branches in this chunk's case matrices; the large grid has been manually or mechanically expanded into direct calls.

The effective control flow is:

1. `main` calls `test<std::string>()`.
2. For C++11 and later, `main` also calls `test<basic_string<char, char_traits<char>, min_allocator<char>>>()`.
3. `test<S>()` calls all `test0<S>()` through `test55<S>()`.
4. In C++20 and later, `test<S>()` also requires every `testNN<S>()` to be constant-expression-valid via `static_assert`.
5. Each visible `testNN<S>()` delegates every comparison to `test`.
6. The helper `test` either asserts the normalized comparison sign or, for out-of-range positions in non-constant evaluation with exceptions enabled, expects `std::out_of_range`.

The chunk also has cross-boundary control flow. Lines 4726-4735 are the tail of `test43<S>()`, whose declaration and earlier calls are outside this range. Lines 5891-6005 dispatch many `testNN` functions defined before the chunk, so the final behavior depends on earlier chunks as well.

## State And Data Model

There is no mutable state owned by this chunk. Test state is represented entirely by temporary `S` objects and scalar parameters passed into `test`.

The key data model is the substring comparison tuple:

```text
source string s, source position pos1, source count n1,
comparison string str, comparison position pos2, comparison count n2,
expected sign
```

Important values exercised in this chunk:

- `s` is consistently `"abcdefghijklmnopqrst"` for the dense matrix, length 20.
- `str` varies among `""`, `"abcde"`, `"abcdefghij"`, and `"abcdefghijklmnopqrst"`.
- `pos1 == 1` tests source substrings beginning at `'b'`, with `n1 == 18`, `19`, and `20`. Counts beyond the end are clipped by `basic_string::compare`.
- `pos1 == 10` tests substrings beginning at `'k'`, including empty (`n1 == 0`), short (`1`, `5`, `9`), exact tail (`10`), and overlong (`11`) ranges.
- `pos1 == 19` tests substrings beginning at the final character `'t'`, including empty and clipped one-character results.
- `pos1 == 20` tests the valid end iterator position, producing an empty source substring even when `n1` is nonzero.
- `pos1 == 21` tests an invalid source position. The expected value argument is `0` in these calls, but it is only relevant when the helper is not taking the exception path.
- `pos2` values include valid starts, exact end positions, and one-past-end invalid positions such as `6` for `"abcde"`, `11` for `"abcdefghij"`, and `21` for `"abcdefghijklmnopqrst"`.
- `n2` values cover zero, in-range counts, exact suffix lengths, and overlong counts that should be clipped.

The expected integers are not compared as exact return values. Only their sign matters through the earlier `sign` helper. Magnitudes such as `19`, `10`, `-9`, and `-20` document the lexical relationship or length difference but intentionally tolerate implementations returning any negative or positive value with the same sign.

## Dependencies

This chunk depends on earlier declarations and includes in the same file:

- `<string>` for `std::string`, `std::basic_string`, and `std::char_traits`.
- `<stdexcept>` for `std::out_of_range` in the helper's exception path.
- `<cassert>` for assertions.
- `min_allocator.h` for the allocator variant used by `main`.
- `test_macros.h` for `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, and `TEST_IGNORE_NODISCARD`.
- Earlier local helpers `sign`, `test`, and `test_npos`.
- Earlier `test0<S>()` through `test43<S>()`, which are dispatched by `test<S>()` and included in the C++20 `static_assert` block.

The chunk's core library dependency is the standard `basic_string::compare(pos1, n1, str, pos2, n2)` overload and, in `test55`, the same overload with defaulted `n2`.

## Risks

- The chunk begins mid-function. A reader examining only this range sees the tail of `test43<S>()` without its declaration or the earlier setup for `pos1 == 1, n1 == 18`.
- The case matrix is highly repetitive and easy to damage with off-by-one or copy/paste errors. The most sensitive values are exact end positions (`pos1 == 20`, `pos2 == str.size()`), one-past-end invalid positions, and overlong counts that must be clipped rather than treated as errors.
- The expected argument is sign-only. This is deliberate for `compare`, but it means the test will not detect changes in the magnitude of the implementation's return value.
- Exception behavior is conditional in the helper. When exceptions are disabled or when constant evaluation suppresses the exception branch, invalid-position calls do not validate the same behavior as runtime exception-enabled builds.
- `pos1 == 21` and invalid `pos2` cases use `0` or other placeholder-looking expected values because the helper is expected to take the `out_of_range` branch. This can be confusing if the helper contract from earlier lines is not read with this chunk.
- Compile-time coverage depends on C++20 constexpr `basic_string` support. In earlier language modes, only runtime assertions are active.

## Unresolved Cross-Chunk References

- The helper implementations and macro definitions are outside this chunk and are required to interpret all `test` and `test_npos` calls.
- The beginning of `test43<S>()` is outside the range; this chunk only contains its final seven `test` calls and closing `return true`.
- The full dense comparison matrix starts in earlier chunks with `test0<S>()` through `test43<S>()`. The dispatcher in this chunk calls them but does not define them here.
- The exact generation strategy for the matrix is not visible. The pattern suggests systematic enumeration of `(pos1, n1, str, pos2, n2)` combinations, but the source generator, if any, is outside this chunk.

