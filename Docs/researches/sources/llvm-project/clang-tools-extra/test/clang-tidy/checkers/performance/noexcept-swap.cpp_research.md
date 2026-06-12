# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/noexcept-swap.cpp
## Purpose
This source is a clang-tidy test asset for `performance-noexcept-swap`. It checks swap functions that should be explicitly marked `noexcept` and avoids unsafe or non-swap declarations. The file has 238 source lines, 18 diagnostic expectation markers, 6 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-noexcept-swap`
- Key classes/structs: `struct is_nothrow_move_constructible`, `struct TemplateNoexceptWithInt {`, `struct TemplateNoexceptWithInt<int> {`, `class A {`, `struct B {`, `struct C {`, `struct D {`, `struct E {`, `struct F {`, `struct G {`
- Representative functions: `throwing_function`, `noexcept_function`, `f`, `swap`, `iter_swap`
Representative declarations and stubs used by the matcher include:
- `namespace std`
- `template <typename T>`
- `static constexpr bool value = __is_nothrow_constructible(T, __add_rvalue_reference(T));`
- `void throwing_function() noexcept(false);`
- `void noexcept_function() noexcept;`
- `template <typename>`
- `static void f() {}`
- `template <>`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:8: warning: swap functions should be marked noexcept [performance-noexcept-swap]`
- `message: :[[@LINE-1]]:6: warning: swap functions should be marked noexcept [performance-noexcept-swap]`
- `message: :[[@LINE-1]]:27: warning: noexcept specifier on swap function evaluates to 'false' [performance-noexcept-swap]`
- `fix: void swap(A &) noexcept ;`
- `fix: void swap(A &, A &) noexcept ;`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-noexcept-swap`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-noexcept-swap %t -- -- -fexceptions`
- Expected diagnostic assertions: 7 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
