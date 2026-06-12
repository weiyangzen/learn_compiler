# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/move-constructor-init.cpp
## Purpose
This source is a clang-tidy test asset for `performance-move-constructor-init`. It checks move constructors that initialize bases or members through copy constructors when `std::move` should be used. The file has 154 source lines, 0 diagnostic expectation markers, 2 fix-it expectation markers, and 7 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-move-constructor-init`
- Key classes/structs: `struct C {`, `struct B {`, `struct D : B {`, `struct E : B {`, `struct F {`, `struct G {`, `struct H : G {`, `struct I {`, `struct J : I {`, `struct K {}; // Has implicit copy and move constructors, is trivially copyable`
- Representative functions: `move`
Representative declarations and stubs used by the matcher include:
- `namespace std {`
- `template <typename T>`
- `const B b;`
- `int I_;`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `fix: #include <utility>`
- `fix: Positive(Movable M) : M_(std::move(M)) {}`
- `note: :[[@LINE+3]]:16: warning: move constructor initializes base class by calling a copy constructor [performance-move-constructor-init]`
- `note: :[[@LINE-8]]:3: note: copy constructor being called`

## Dependencies
- Direct includes/imports: `#include <s.h>`, `#include <type_traits>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-move-constructor-init`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-move-constructor-init,modernize-pass-by-value %t -- \`; `-config='{CheckOptions: \`; `{modernize-pass-by-value.ValuesOnly: true}}' -- -isystem %S/../Inputs/Headers`
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Expected note assertions are present through `CHECK-NOTES`, tying diagnostics back to candidate constructors or instantiation sites.
- Language mode is C++ or header parsing under the driver command.
