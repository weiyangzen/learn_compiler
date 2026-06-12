# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/trivially-destructible.cpp
## Purpose
This source is a clang-tidy test asset for `performance-trivially-destructible`. It checks cases where destructors prevent trivial destructibility and can be removed or defaulted safely. The file has 84 source lines, 6 diagnostic expectation markers, 6 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-trivially-destructible`
- Key classes/structs: `struct TriviallyDestructible1 {`, `struct TriviallyDestructible2 : TriviallyDestructible1 {`, `struct NotTriviallyDestructible1 : TriviallyDestructible2 {`, `struct MaybeTriviallyDestructible1 {`, `struct MaybeTriviallyDestructible2 : T {`, `struct MaybeTriviallyDestructible1<T *> {`, `struct MaybeTriviallyDestructible1<double>: TriviallyDestructible1 {`, `struct NotTriviallyDestructible2 {`, `struct NotTriviallyDestructible3: NotTriviallyDestructible2 {`
Representative declarations and stubs used by the matcher include:
- `int a;`
- `template <class T>`
- `template struct MaybeTriviallyDestructible1<int>;`
- `template <>`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:3: warning: class 'NotTriviallyDestructible1' can be made trivially destructible by defaulting the destructor on its first declaration [performance-trivially-destructible]`
- `message: :[[@LINE-1]]:28: note: destructor definition is here`
- `message: :[[@LINE-1]]:3: warning: class 'MaybeTriviallyDestructible1<T *>' can be made trivially destructible by defaulting the destructor on its first declaration [performance-trivially-destructible]`
- `fix: ~NotTriviallyDestructible1() = default;`
- `fix: // to-be-removed`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-trivially-destructible`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-trivially-destructible %t`; `grep -Ev "// *[A-Z-]+:" %s > %t.cpp`; `clang-tidy %t.cpp -checks='-*,performance-trivially-destructible' -fix --`; `clang-tidy %t.cpp -checks='-*,performance-trivially-destructible' -warnings-as-errors='-*,performance-trivially-destructible' --`
- Expected diagnostic assertions: 6 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
