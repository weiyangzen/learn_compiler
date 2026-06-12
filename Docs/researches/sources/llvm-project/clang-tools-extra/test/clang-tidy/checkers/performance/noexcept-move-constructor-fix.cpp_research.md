# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/noexcept-move-constructor-fix.cpp
## Purpose
This source is a clang-tidy test asset for `performance-noexcept-move-constructor`. It checks move constructors and move assignment operators that should be marked `noexcept` for container performance and exception guarantees. This fix-it-focused variant verifies edits to add `noexcept` to move operations while preserving declarations that should not change. The file has 63 source lines, 0 diagnostic expectation markers, 13 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-noexcept-move-constructor`
- Key classes/structs: `struct C_1 {`, `struct C_2 {`, `struct C_3 {`, `struct C_4 {`, `struct C_5 {`, `struct C_6 {`
Representative declarations and stubs used by the matcher include:
- `template <class T>`
- `auto operator=(C_5&& a)->C_5<T> = default;`
- `auto operator=(C_6&& a)->C_6<T>;`
- `auto C_6<T>::operator=(C_6<T>&& a) -> C_6<T> {}`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `fix: C_1(C_1&& a)  noexcept :C_1(5) {}`
- `fix: C_1& operator=(C_1&&)  noexcept { return *this; }`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-noexcept-move-constructor`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-noexcept-move-constructor %t -- -- -fexceptions`
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
