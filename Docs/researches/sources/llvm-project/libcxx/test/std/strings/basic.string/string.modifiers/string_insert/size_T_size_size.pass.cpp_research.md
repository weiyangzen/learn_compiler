# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_insert/size_T_size_size.pass.cpp

## Purpose

This libc++ conformance test targets the C++17 string-view-like overload `basic_string::insert(size_type pos1, const T& t, size_type pos2, size_type n = npos)`, noted in the file comment as primarily testing `string_view` insertion. It verifies that a string can insert a substring selected from a non-string view-like object, including truncation when `n` extends past the source view, no-op insertions, out-of-range handling, and C++20 constexpr behavior.

The table is intentionally broad. It covers insertion into empty, short, medium, and longer destination strings, source views of sizes 0, 5, 10, and 20, destination positions before, inside, and at end, source subpositions at boundaries and past boundaries, explicit counts, and the default `npos` count.

## Important APIs/Data Structures

- `S::insert(size_type pos1, const SV& sv, size_type pos2, size_type n)` is the main overload under test.
- `S::insert(size_type pos1, const SV& sv, size_type pos2)` is tested separately by `test_npos` to exercise the default `n = npos` behavior.
- Template parameters `S` and `SV` separate the destination string type from the source view type. A `static_assert((!std::is_same<S, SV>::value), "")` guards that the test is not accidentally selecting the `basic_string` overload.
- `sv.size()` is used to decide whether `pos2` is valid and to predict exception behavior.
- `std::out_of_range` is the expected exception for invalid `pos1` or `pos2` during runtime execution when exceptions are enabled.
- `TEST_IS_CONSTANT_EVALUATED` prevents runtime exception-path testing during constant evaluation.

## Control Flow

The helper `test` snapshots the original destination string, checks whether `pos1 <= old_size` and `pos2 <= sv.size()`, then either performs insertion and checks the expected string or expects `std::out_of_range` while verifying the original string remains unchanged. The `test_npos` helper has the same structure but calls the three-argument overload with the implicit `npos` count.

The main case matrix is split into `test0` through `test31` to keep each constexpr function within compiler evaluation limits. `test0` through `test29` cover explicit `n` combinations across destination sizes and positions. `test30` covers default-count insertion from a source position to the end of the view. `test31` covers additional C++17 view-conversion/overload-selection behavior near the end of the file.

The aggregator template calls each numbered test at runtime. For C++20 and later, it also uses `static_assert` on each numbered test so the same behaviors are checked during constant evaluation. `main` instantiates the suite for supported destination/view combinations gated by `TEST_STD_VER`.

## Dependencies

- Standard headers: `<string>`, `<stdexcept>`, and `<cassert>`.
- libc++ test support: `test_macros.h` and `min_allocator.h`.
- The file depends on test macros for standard-version gating, constexpr annotation, disabled-exception detection, and constant-evaluation detection.
- `main` instantiates `SV` as `std::string_view` for `std::string` and, in C++11-and-later test modes, as `std::basic_string_view<char, std::char_traits<char>>` for the `min_allocator` string specialization.

## Integration Points

This file integrates the C++17 string-view-compatible insertion overload into the existing `basic_string` modifier test suite. It is specifically positioned to catch overload-resolution regressions between the string overloads and the template `T` overload by requiring `S` and `SV` to differ.

The numbered constexpr-friendly split is an integration detail with compiler limits and libc++'s test infrastructure. It lets the test remain exhaustive without placing the entire case matrix in one constant-evaluated function.

## Risks

- The file is large and table-driven, so accidental edits to expected strings can silently weaken coverage if they still compile but no longer represent the intended substring.
- Correct exception guarantees matter: invalid destination or source positions must throw `std::out_of_range` and leave the destination unchanged.
- Overload resolution is a key risk. If `SV` becomes too string-like, the test may select a different overload unless the `static_assert` and type setup continue to prevent it.
- Constant-evaluation paths skip runtime exception tests, so runtime builds with exceptions remain important for the invalid-position cases.
- Because this file focuses on string-view-like input, it does not include ASan-specific checks unlike several pointer/string overload tests in the same directory.

## Test/Build Signals

- Runtime success requires all numbered test functions to return true and every `assert`/`LIBCPP_ASSERT` to pass.
- Exception-enabled runtime builds must observe `std::out_of_range` for `pos1 > old_size` or `pos2 > sv.size()` and preserve the original string.
- C++20 and later builds must compile all numbered `static_assert` checks, validating constexpr insertion for valid cases.
- `main` always runs the `std::string`/`std::string_view` instantiation, and `TEST_STD_VER >= 11` adds the `min_allocator` string paired with `std::basic_string_view`.
