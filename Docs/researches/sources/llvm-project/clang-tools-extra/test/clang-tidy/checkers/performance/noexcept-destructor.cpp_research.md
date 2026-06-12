# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/noexcept-destructor.cpp
## Purpose
This source is a clang-tidy test asset for `performance-noexcept-destructor`. It checks destructors that are missing `noexcept` or whose noexcept specification evaluates to false. The file has 306 source lines, 13 diagnostic expectation markers, 6 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-noexcept-destructor`
- Key classes/structs: `struct Empty`, `struct IntWrapper {`, `struct FalseT {`, `struct TrueT {`, `struct ThrowOnAnything {`, `struct B {`, `struct D {`, `struct E {`, `struct F {`, `struct G {`
- Representative functions: `throwing_function`, `f`, `noexcept_function`, `testTemplates`, `value`
Representative declarations and stubs used by the matcher include:
- `int value;`
- `template <typename T>`
- `static constexpr bool value = false;`
- `static constexpr bool value = true;`
- `static constexpr bool kFalse = false;`
- `template <typename>`
- `void throwing_function() noexcept(false) {}`
- `template <typename T> struct TemplatedType {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:17: warning: noexcept specifier on the destructor evaluates to 'false' [performance-noexcept-destructor]`
- `message: :[[@LINE-1]]:17: warning: noexcept specifier on the destructor evaluates to 'false'`
- `message: :[[@LINE-1]]:3: warning: destructors should be marked noexcept [performance-noexcept-destructor]`
- `fix: ~G() noexcept  = default;`
- `fix: ~K() noexcept  = default;`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-noexcept-destructor`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-noexcept-destructor %t -- -- -fexceptions`
- Expected diagnostic assertions: 3 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
