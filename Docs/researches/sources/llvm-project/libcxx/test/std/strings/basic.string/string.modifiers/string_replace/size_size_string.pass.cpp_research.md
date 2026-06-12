# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_replace/size_size_string.pass.cpp

## Purpose

This libc++ conformance test verifies `basic_string::replace(size_type pos1, size_type n1, const basic_string& str)`, marked `constexpr` since C++20. It checks replacing a selected range with another `basic_string`, including empty replacements, insertions, deletions, full replacement, erase counts beyond the suffix, invalid positions, allocator variants, and the LWG 2946 initializer-list ambiguity regression.

## Important APIs and Data Structures

- The tested API is `s.replace(pos1, n1, str)`, where `str` is an `S` object rather than a raw pointer.
- `std::basic_string` is tested as `std::string`, `min_allocator` string, and `safe_allocator` string.
- The templated `test<S>` helper records original state, performs replacement, and checks expected content, size, invariants, and ASan annotations.
- Replacement length is `str.size()`, which distinguishes this overload from pointer and repeated-character overloads.
- The file includes a targeted C++11-and-later block for LWG 2946: `s.replace(0, 1, {"abc", 1})` must produce `"a"`, showing the braced argument resolves to a one-character string view/source rather than replacing with the full literal.

## Control Flow

`test<S>` branches on position validity. For valid positions, it calls `replace(pos1, n1, str)`, checks `s.__invariants()`, compares the full string with the expected value, verifies `old_size - min(n1, old_size - pos1) + str.size()`, and validates ASan annotations.

For invalid positions, when exceptions are enabled and the helper is not constant-evaluated, it expects `std::out_of_range` and checks that `s` still equals the saved original. `test0`, `test1`, and `test2` provide broad table coverage over empty, 5-character, 10-character, and 20-character original strings; replacement strings of length 0, 5, 10, and 20; positions at start, middle, end, and invalid one-past bounds; and erase counts around suffix lengths.

`test<S>()` invokes the three case groups and repeats them as C++20 `static_assert` checks. After those generic checks, a C++11-or-newer LWG 2946 regression case runs for `std::string`. `main` applies the template to the default string and allocator-specialized strings.

## Dependencies

- Standard headers: `<string>`, `<stdexcept>`, `<algorithm>`, and `<cassert>`.
- libc++ test support headers: `test_macros.h`, `min_allocator.h`, and `asan_testing.h`.
- `LIBCPP_ASSERT(s.__invariants())` and `is_string_asan_correct(s)` couple the test to libc++ implementation and sanitizer test support.
- Exception behavior depends on `TEST_HAS_NO_EXCEPTIONS`; compile-time validation depends on `TEST_STD_VER > 17`.

## Integration Points

This file covers the `basic_string` source overload in the `string_replace` modifier suite. It complements source-pointer and repeated-character tests by exercising replacement from another string object and therefore source-size and overload-resolution behavior.

The allocator variants validate the overload under alternate allocator implementations. ASan checks verify annotated storage after string-to-string mutation. The LWG 2946 block integrates a standards defect-resolution regression into the same overload area, guarding against incorrect overload selection for braced arguments.

## Risks

- The source and destination strings are passed as separate values, so self-replacement and aliasing behavior are not the focus of this file.
- The expected-result matrix is large and literal-heavy, which makes review and future updates prone to off-by-one string mistakes.
- Exception guarantees are runtime-only because throwing cases are skipped during constant evaluation.
- The LWG 2946 case is small but semantically important; removing it could allow overload-resolution regressions that the broad replacement matrix would not catch.

## Test and Build Signals

Passing this file signals that replacing with another `basic_string` uses `str.size()` as the inserted length, clips erase ranges correctly, supports insert/delete/growth/shrink behavior, leaves strings unchanged on invalid positions, works with libc++ allocator test types, preserves internal and ASan string invariants, supports C++20 constexpr valid cases, and maintains the LWG 2946 overload-resolution expectation.
