# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/no-automatic-move-allowed-types.cpp
## Purpose
This source is a clang-tidy test asset for `performance-no-automatic-move`. It checks return paths where local const objects cannot be automatically moved and therefore force copy construction. This variant configures allowed type patterns, so it documents which copies are intentionally exempt and which non-allowed type still emits a diagnostic. The file has 40 source lines, 1 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-no-automatic-move`
- Key classes/structs: `struct Obj {`, `struct NonTemplate {`, `struct Other {`, `struct OtherNonTemplate {`
- Representative functions: `Make`, `PositiveNonTemplate`, `PositiveOtherNonTemplate`
Representative declarations and stubs used by the matcher include:
- `template <typename T>`
- `const Obj obj = Make<Obj>();`
- `const Other obj = Make<Other>();`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:10: warning: constness of 'obj' prevents automatic move [performance-no-automatic-move]`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-no-automatic-move`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy -std=c++11-or-later %s performance-no-automatic-move %t -- \`; `-config="{CheckOptions: {performance-no-automatic-move.AllowedTypes: '::Obj'}}"`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
