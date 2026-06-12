# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_T_size_size.pass.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_781c5739130f_0001: lines 1-4657
- chunk_da1e91548736_0002: lines 4658-6050

## Synthesized Findings

### chunk_781c5739130f_0001 lines 1-4657

# Chunk Research: chunk_781c5739130f_0001

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_T_size_size.pass.cpp`
Line range: 1-4657

## Scope

This chunk is the opening 4,657-line slice of a libc++ conformance test for:

```cpp
template <typename T>
int basic_string::compare(size_type pos1, size_type n1, const T& t,
                          size_type pos2, size_type n2 = npos) const;
```

The header comment says the test is mostly exercising the string-view overload path. The chunk includes the license banner, standard/library test includes, helper functions, and the generated comparison matrix from `test0` through complete `test42`, plus the first 23 calls in `test43`. The range ends inside `test43`; the file-level driver, `main`, `test_npos` call sites, overload-resolution checks, and later generated cases are outside this chunk.

## APIs And Test Helpers

- Includes standard headers `<string>`, `<stdexcept>`, and `<cassert>`.
- Includes libc++ test support headers `"min_allocator.h"` and `"test_macros.h"`.
- Defines `TEST_CONSTEXPR_CXX20 int sign(int x)` on lines 25-31. It normalizes a raw comparison result to `-1`, `0`, or `1`, letting tests compare ordering rather than requiring a specific magnitude from `basic_string::compare`.
- Defines `template <class S, class SV> TEST_CONSTEXPR_CXX20 void test(...)` on lines 33-55. This is the main assertion helper for the five-argument overload with explicit `n2`.
- Defines `template <class S, class SV> TEST_CONSTEXPR_CXX20 void test_npos(...)` on lines 57-73. This helper validates the overload using the default `n2 = npos`; no call sites for it are present in this chunk.
- Defines generated `template <class S, class SV> TEST_CONSTEXPR_CXX20 bool testN()` functions beginning at line 75. In this chunk, `test0` through `test42` are complete and `test43` is partial.

The `S` template parameter is expected to be a `std::basic_string` specialization and `SV` is expected to be a distinct string-view-like type. The helpers enforce that with `static_assert((!std::is_same<S, SV>::value), "")`, which ensures the tested `compare` overload receives a type such as `std::basic_string_view` instead of accidentally selecting a same-type string overload.

## Generated Case Matrix

The visible generated tests are a dense matrix of calls shaped as:

```cpp
test(S("..."), pos1, n1, SV("..."), pos2, n2, expected);
```

Each call compares `s.substr(pos1, n1)` against `sv.substr(pos2, n2)`, subject to the standard `compare` precondition/exception rules for invalid positions. The expected integer is not used for its exact value; only `sign(expected)` is compared with `sign(s.compare(...))`.

Visible coverage includes:

- Source strings `""`, `"abcde"`, `"abcdefghij"`, and `"abcdefghijklmnopqrst"`.
- View strings `""`, `"abcde"`, `"abcdefghij"`, and `"abcdefghijklmnopqrst"`.
- In-range and one-past/end-adjacent positions such as `0`, `1`, `2`, `4`, `5`, `6`, `9`, `10`, `11`, `19`, `20`, and `21`, depending on string length.
- Substring lengths of `0`, small positive values, exact remaining lengths, and lengths exceeding the remaining range. Overlong `n1`/`n2` values rely on `basic_string`/`basic_string_view` truncation semantics rather than throwing.
- Equal substrings, prefix/length-only ordering, and lexicographic ordering where the first unequal character determines the sign.
- Invalid-position cases such as `pos1 > s.size()` or `pos2 > sv.size()`, which are routed through exception checks when runtime exceptions are enabled.

Within this requested range there are 4,323 visible `test(S(...), ...)` calls and one visible `test_npos` definition. There are no `test_npos(...)` invocations inside the chunk.

## Control Flow

The chunk has simple but important test-control flow:

1. `sign` maps an integer result to comparison sign.
2. `test` checks whether `pos1 <= s.size()` and `pos2 <= sv.size()`.
3. If both positions are valid, it calls `s.compare(pos1, n1, sv, pos2, n2)`, normalizes the result through `sign`, and asserts it matches the normalized expected sign.
4. If either position is invalid and exceptions are available, runtime execution attempts the call and expects `std::out_of_range`.
5. Exception-path testing is skipped during constant evaluation with `!TEST_IS_CONSTANT_EVALUATED`, because throwing is not usable for these constexpr assertions.
6. Each generated `testN` function executes a straight-line sequence of `test(...)` calls and returns `true`.

There are no loops, mutation-heavy branches, local data structures, or file-scope objects in this chunk. The generated matrix is intentionally unrolled, probably to keep each conformance case explicit and constexpr-friendly.

## State And Data Effects

- The chunk defines only functions/templates; it has no mutable global state.
- The local state in each helper call consists of temporary `S` and `SV` objects built from string literals plus position/length/expected integer arguments.
- The tested API is logically read-only: `compare` is invoked on a `const S&` and should not mutate the string or the view.
- Assertions are the only side effect in successful valid-position paths.
- In invalid-position runtime paths, the side effect is exception observation: the test fails if no exception is thrown and passes only if `std::out_of_range` is caught.
- Temporaries exercise allocator behavior indirectly when `S` is later instantiated with standard and test allocators outside this chunk.

## Dependencies

- `std::basic_string::compare` provides the API under test.
- `std::basic_string_view` is the intended `SV` type, per the file comment and the out-of-chunk test driver.
- `std::char_traits<CharT>` determines lexicographic comparison and character ordering when the driver instantiates the tests.
- `std::out_of_range` is required for invalid `pos1`/`pos2` exception checks.
- `assert` reports failed conformance expectations.
- `TEST_CONSTEXPR_CXX20`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, and `TEST_IGNORE_NODISCARD` come from libc++ `test_macros.h`.
- `min_allocator.h` is included in this chunk for out-of-chunk allocator instantiations.
- The out-of-chunk driver later instantiates these templates for `char` with `std::allocator` and, in C++11 and later, `min_allocator`.

## Risks And Invariants

- The expected values intentionally encode only ordering sign. Changing `test` to compare exact integer values would be non-portable because `basic_string::compare` is only specified by sign, not magnitude.
- The helpers depend on `SV` being different from `S`. Removing the `static_assert` could allow a wrong overload to be tested without obvious source-level changes.
- The valid-position condition is `pos <= size`, not `pos < size`. One-past-the-end positions are valid and should compare empty substrings.
- Oversized `n1` and `n2` are expected to truncate to the available suffix. Treating those lengths as invalid would be a behavioral regression.
- The exception path must remain disabled during constant evaluation. Otherwise C++20 constexpr test instantiations could become ill-formed or fail for the wrong reason.
- This chunk is mostly generated data. Single-line expected-value changes are high risk because they can silently weaken or invert one matrix case while the surrounding pattern still looks regular.
- The requested line range ends in the middle of `test43`, so this chunk is not a complete standalone translation unit or even a complete list of visible generated tests.

## Unresolved Cross-Chunk References

- `test43` continues after line 4657. Its remaining calls and `return true;` are outside this chunk.
- Generated tests `test44` through `test56` are outside this chunk.
- The out-of-chunk `template <class CharT, template <class> class Alloc> void test()` function calls all generated `testN` functions and adds `static_assert` coverage for C++20 and later.
- The out-of-chunk `main` function selects concrete instantiations: `char` with `std::allocator`, and `char` with `min_allocator` when `TEST_STD_VER >= 11`.
- `test_npos` is defined here but exercised only later in the file.
- Later overload-resolution checks involving string literals, arrays, string views, and `std::string::npos` are outside this range.
- The exact macro definitions for constexpr, exception, nodiscard, and constant-evaluation behavior live in libc++ test support headers rather than this file.


### chunk_da1e91548736_0002 lines 4658-6050

# Chunk Research: chunk_da1e91548736_0002

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_T_size_size.pass.cpp`
Line range: 4658-6050

## Scope

This chunk is the tail of a libc++ conformance test for `std::basic_string::compare(size_type pos1, size_type n1, const T& t, size_type pos2, size_type n2 = npos) const`, with `T` primarily exercised as `std::basic_string_view`. The requested range starts inside `test43` and continues through the end of the file, covering the remaining generated comparison matrix, a few overload-resolution checks, the type/allocator dispatcher, and `main`.

## APIs and Test Surfaces

- `test43<S, SV>()` is partially visible at lines 4658-4737. The visible part continues table-driven calls into the shared `test` helper for source string `"abcdefghijklmnopqrst"` with `pos1 == 1` and larger `n1` values, including `n1 == 9` and `n1 == 18`.
- `test44<S, SV>()` at lines 4739-4843 continues the same source position family for `pos1 == 1`, mainly `n1 == 18` and `n1 == 19`.
- `test45<S, SV>()` at lines 4845-4949 completes `pos1 == 1` cases through `n1 == 20`, then starts `pos1 == 10, n1 == 0`.
- `test46<S, SV>()` through `test50<S, SV>()` at lines 4951-5479 cover source substrings beginning around the middle of the 20-character test string: `pos1 == 10` with `n1 == 0`, `1`, `5`, `9`, `10`, and `11`, followed by `pos1 == 19, n1 == 0`.
- `test51<S, SV>()` and `test52<S, SV>()` at lines 5481-5691 cover near-end source substrings, especially `pos1 == 19` with `n1 == 1` and `2`, then begin `pos1 == 20, n1 == 0`.
- `test53<S, SV>()` at lines 5693-5797 completes `pos1 == 20, n1 == 0` and covers `pos1 == 20, n1 == 1`.
- `test54<S, SV>()` at lines 5799-5879 completes `pos1 == 20, n1 == 1` and covers out-of-range source position `pos1 == 21, n1 == 0`.
- `test55<S, SV>()` at lines 5881-5890 exercises the `test_npos` helper, which calls the overload with defaulted `n2 == npos`.
- `test56<S, SV>()` at lines 5892-5917 is not table-generated. It asserts overload-resolution behavior for calls using string literals, a string-view-like `SV`, and a `char[]`.
- `test<CharT, Alloc>()` at lines 5919-6041 instantiates `S = std::basic_string<CharT, std::char_traits<CharT>, Alloc<CharT>>` and `SV = std::basic_string_view<CharT, std::char_traits<CharT>>`, then calls every `test0` through `test56`. Under `TEST_STD_VER > 17`, the same calls are repeated inside `static_assert`, checking C++20 constexpr support.
- `main` at lines 6043-6050 runs the dispatcher for `char` with `std::allocator`, and for C++11 and later also with `min_allocator`.

The visible tests all depend on the earlier-file helpers `test`, `test_npos`, and `sign`. Those helpers normalize compare results to their sign, assert expected ordering, and check `std::out_of_range` behavior for invalid `pos1` or `pos2` when exceptions are enabled and the expression is not constant-evaluated.

## Control Flow

The chunk is straight-line test execution. Each `testNN` template returns `true` after a fixed list of helper calls. There are no local branches in the generated comparison tables; branching is delegated to the earlier helper functions.

The main runtime path is:

1. `main` calls `test<char, std::allocator>()`.
2. For C++11 and later, `main` also calls `test<char, min_allocator>()`.
3. Each dispatcher instantiation calls `test0` through `test56` in order.
4. In C++20 and later modes, `static_assert(testNN<S, SV>())` repeats the suite at compile time, so the same comparison matrix must be valid in constant evaluation.

`test56` has direct `assert` calls rather than going through `test`. It intentionally compares `"MNOP"` against `"QRST"`, `"CDEF"`, and a `char[]` to distinguish overload choices involving `const char*`, `T`, and the five-argument overload with `npos`.

## State and Data

There is no persistent mutable state in this chunk. Test state is encoded entirely in local temporaries and call arguments:

- The comparison corpus is made from string literals of length 0, 5, 10, and 20, with the visible chunk focusing on the 20-character source string.
- Source positions in this chunk cover valid positions near the start/middle/end (`1`, `10`, `19`, `20`) and invalid end-plus-one position (`21`).
- Source lengths include zero-length substrings, lengths that fit within the source, and lengths that exceed remaining characters and are therefore clamped by `basic_string::compare` semantics.
- Target positions include valid positions, end positions, and out-of-range positions such as `21` against a 20-character view.
- Expected values are integer magnitudes such as `19`, `10`, `-9`, or `0`, but the helper compares only their sign for the core table cases.

`test56` uses local `S s = "MNOP"`, `SV sv = "CDEF"`, and `char arr[] = "MNOP"` to force conversions and overload selection. It also references `std::string::npos`; this is safe for the current `char`-only instantiations but is a visible coupling to `std::string` rather than `S::npos`.

## Dependencies

- Standard library headers and facilities from earlier in the file: `<string>`, `<stdexcept>`, `<cassert>`, `std::basic_string`, `std::basic_string_view`, `std::char_traits`, `std::allocator`, `std::string::npos`, and `std::out_of_range`.
- libc++ test infrastructure: `test_macros.h` supplies `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, and `TEST_IGNORE_NODISCARD`.
- libc++ allocator test support: `min_allocator.h` supplies `min_allocator`.
- Earlier-file templates: `test`, `test_npos`, and all `test0` through `test42` are required for the dispatcher in this chunk to compile and run.

## Risks and Edge Cases

- The line range begins mid-function. The first visible calls at lines 4658-4735 rely on the unseen `test43` declaration and earlier calls, so this chunk cannot independently establish the full intent of `test43`.
- The generated matrix is large and repetitive. A single incorrect expected sign can be hard to review manually because most behavior is encoded as data arguments rather than named cases.
- The helper normalizes results with `sign`, so it intentionally does not verify exact implementation return values from `compare`, only ordering sign. That matches the standard contract but may hide implementation-specific magnitude changes.
- Out-of-range behavior depends on whether exceptions are enabled and whether the call is in constant evaluation. Compile-time `static_assert` paths avoid exception-check branches via `TEST_IS_CONSTANT_EVALUATED`.
- `test56` uses `std::string::npos` instead of `S::npos`. This chunk is instantiated only with `CharT == char`, so it works here, but the pattern would be risky if the dispatcher were generalized to non-`char` strings.
- The overload-resolution checks in `test56` depend on subtle differences between four-argument and five-argument calls. In particular, `s.compare(0, 4, "QRST", 0)` selects the `const char*` overload where the fourth argument is a count, while `s.compare(0, 4, "QRST", 0, std::string::npos)` can form a string-like object and compare from offset zero to `npos`.

## Unresolved Cross-Chunk References

- Definitions and full behavior of `sign`, `test`, and `test_npos` are outside the requested line range but are necessary to understand assertion semantics and exception handling.
- The beginning of `test43` is outside the chunk, so its complete case group is split across chunk boundaries.
- `test0` through `test42` are outside this chunk but are called by the visible dispatcher and static assertions.
- File-level test metadata, including the standard synopsis comment and include directives, is outside the requested range but identifies the API under test.

