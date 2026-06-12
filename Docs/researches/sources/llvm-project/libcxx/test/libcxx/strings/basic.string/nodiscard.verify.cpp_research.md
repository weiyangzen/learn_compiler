# Research: sources/llvm-project/libcxx/test/libcxx/strings/basic.string/nodiscard.verify.cpp

## Purpose
- This file is a libc++ verify test that intentionally relies on expected compiler diagnostics covering std::basic_string ABI, size, alignment, sanitization, nodiscard, and nonnull checks.
- The immediate focus is diagnostics emitted when nodiscard return values are ignored.
- Source comments/directives that define the test intent include: `check that <string> functions are marked [[nodiscard]]`; `std::hash<>`; `expected-warning@+1 {{ignoring return value of function declared with 'nodiscard' attribute}}`.

## Important APIs/Data Structures
- Library/internal names observed in the source: `std::string`, `std::string_view`, `std::stoi`, `std::stol`, `std::stoll`, `std::stoull`, `std::stof`, `std::stod`, `std::stold`, `std::to_string`, `std::wstring`, `std::to_wstring`, `std::hash`, `std::string_literals`, `TEST_STD_VER`, `TEST_HAS_NO_WIDE_CHARACTERS`, `TEST_HAS_NO_CHAR8_T`.
- Local helper declarations used by the test: `prval`, `test`, `test_nonmembers`.
- Important call/assertion sites include: `str.at`, `cstr.at`, `str.c_str`, `str.data`, `cstr.data`, `str.substr`, `str.front`, `cstr.front`, `str.back`, `cstr.back`, `str.begin`, `cstr.begin`, `str.end`, `cstr.end`, `str.rbegin`, `cstr.rbegin`.

## Control Flow
- The file compiles as a negative/diagnostic test: expressions are deliberately written in forms that should trigger warnings or errors annotated with `expected-*` comments.
- There is no runtime path to validate; success is matching the compiler diagnostics requested by the annotations.

## Dependencies
- Headers included: `<string>`, `<string_view>`, `"test_macros.h"`.
- Other local test-support dependencies are declared by the source but were not researched here: `test_macros.h`.

## Integration Points
- This file integrates with the libc++ lit test suite through its directory placement and suffix (`.pass.cpp`, `.compile.pass.cpp`, `.verify.cpp`, `.assert.pass.cpp`, header, or generator).
- It exercises libc++ implementation details or standard-library APIs from the test side; the production headers are included but not modified by this work item.
- The verify annotations are part of the compiler-output contract for the test and must stay synchronized with diagnostic wording/counts.

## Risks
- Expected diagnostics are intentionally fragile: compiler warning text, overload resolution, or attribute placement changes can break the test without changing runtime behavior.

## Test/Build Signals
- Assertion/diagnostic counts observed in the source: `static_assert=0`, `LIBCPP_STATIC_ASSERT=0`, `assert=0`, `TEST_LIBCPP_ASSERT_FAILURE=0`, `expected-diagnostics=118`.
- No explicit lit feature restrictions were present in the source; normal libc++ test-suite defaults apply.
- Representative expected-diagnostic annotations: `str[0];     // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}` `cstr[0];    // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}` `str.at(0);  // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`.
- A passing result means the file compiles and, for runtime tests, its `main` path exits without failed assertions under the configured libc++ test mode.

