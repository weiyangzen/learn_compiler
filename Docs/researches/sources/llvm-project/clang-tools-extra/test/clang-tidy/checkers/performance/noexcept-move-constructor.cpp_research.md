# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/noexcept-move-constructor.cpp
## Purpose
This source is a clang-tidy test asset for `performance-noexcept-move-constructor`. It checks move constructors and move assignment operators that should be marked `noexcept` for container performance and exception guarantees. The file has 416 source lines, 30 diagnostic expectation markers, 16 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-noexcept-move-constructor`
- Key classes/structs: `struct is_nothrow_move_constructible`, `struct Empty`, `struct IntWrapper {`, `struct FalseT {`, `struct TrueT {`, `struct ThrowOnAnything {`, `class A {`, `struct B {`, `struct C {`, `struct D {`
- Representative functions: `throwing_function`, `f`, `g`, `noexcept_function`, `testTemplates`, `value`
Representative declarations and stubs used by the matcher include:
- `namespace std`
- `template <typename T>`
- `static constexpr bool value = __is_nothrow_constructible(T, __add_rvalue_reference(T));`
- `int value;`
- `static constexpr bool value = false;`
- `static constexpr bool value = true;`
- `static constexpr bool kFalse = false;`
- `template <typename>`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:3: warning: move constructors should be marked noexcept [performance-noexcept-move-constructor]`
- `message: :[[@LINE-1]]:6: warning: move assignment operators should be marked noexcept [performance-noexcept-move-constructor]`
- `message: :[[@LINE-1]]:20: warning: noexcept specifier on the move constructor evaluates to 'false' [performance-noexcept-move-constructor]`
- `fix: A(A &&) noexcept ;`
- `fix: A &operator=(A &&) noexcept ;`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-noexcept-move-constructor`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-noexcept-move-constructor %t -- -- -fexceptions`; `%check_clang_tidy -std=c++17-or-later -check-suffixes=,ERR %s performance-noexcept-move-constructor %t \`; `-- --fix-errors -- -fexceptions -DENABLE_ERROR`
- Expected diagnostic assertions: 5 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
