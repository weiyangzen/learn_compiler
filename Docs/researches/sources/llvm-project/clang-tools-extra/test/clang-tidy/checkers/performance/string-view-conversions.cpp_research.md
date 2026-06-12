# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/string-view-conversions.cpp
## Purpose
This source is a clang-tidy test asset for `performance-string-view-conversions`. It checks constructions of `std::string` from string-view-like objects when a direct string view conversion or overload avoids extra work. The file has 173 source lines, 23 diagnostic expectation markers, 23 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-string-view-conversions`
- Key classes/structs: `struct TakesStringView {`, `struct StringBuilder {`
- Representative functions: `foo_sv`, `foo_wsv`, `foo_str`, `foo_wstr`, `append`, `positive`, `var`, `negative`
Representative declarations and stubs used by the matcher include:
- `using namespace std::literals::string_literals;`
- `using namespace std::literals::string_view_literals;`
- `void foo_sv(int p1, std::string_view p2, double p3);`
- `void foo_wsv(int p1, std::wstring_view p2, double p3);`
- `void foo_wsv(std::wstring_view p2);`
- `void foo_str(int p1, const std::string& p2, double p3);`
- `void foo_wstr(int p1, const std::wstring& p2, double p3);`
- `void positive(std::string_view sv, std::wstring_view wsv) {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:14: warning: redundant conversion to 'std::string' (aka 'basic_string<char>') and then back to 'basic_string_view<char, std::char_traits<char>>' [performance-string-view-conversions]`
- `message: :[[@LINE-1]]:14: warning: redundant conversion to 'const std::basic_string<char>' and calling .c_str() and then back to 'std::string_view' (aka 'basic_string_view<char>') [performance-string-view-conversions]`
- `message: :[[@LINE-1]]:14: warning: redundant conversion to 'const std::basic_string<char>' and calling .data() and then back to 'std::string_view' (aka 'basic_string_view<char>') [performance-string-view-conversions]`
- `fix: foo_sv(42, sv, 3.14);`
- `fix: foo_sv(42, "Hello, world", 3.14);`

## Dependencies
- Direct includes/imports: `#include <string>`, `#include <utility>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-string-view-conversions`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy -std=c++17-or-later %s performance-string-view-conversions %t`
- Expected diagnostic assertions: 8 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
