# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/use-std-move.cpp
## Purpose
This source is a clang-tidy test asset for `performance-use-std-move`. It checks assignments from soon-dead source objects where using `std::move` would select cheaper move assignment. The file has 398 source lines, 20 diagnostic expectation markers, 20 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-use-std-move`
- Key classes/structs: `struct NonTrivialMoveAssign {`, `struct TrivialMoveAssign {`, `struct NoMoveAssign {`, `struct NoDefaultedMoveAssign {`, `struct PrivateMoveAssign {`, `struct SomeRecord {`, `struct NonConvertibleNonTrivialMoveAssignFromMember {`, `struct ConvertibleNonTrivialMoveAssignToMember {`, `struct fwd_cls;`, `struct fwd_cls {`
- Representative functions: `stuff`, `use`, `ConvertibleNonTrivialMoveAssign`, `NonProfitableNonTrivialMoveAssignPointer`, `ConvertibleNonTrivialMoveAssignFromLValue`, `NonConvertibleNonTrivialMoveAssignAlreadyMoved`, `NonConvertibleNonTrivialMoveAssignFromLValueAlreadyMoved`, `ConvertibleNonTrivialMoveAssignWithinMethod`, `SomeFunction`, `ConvertibleNonTrivialMoveAssignShadowing`
- Preprocessor entries: `#define ASSIGN(x, y) x = y`
Representative declarations and stubs used by the matcher include:
- `void stuff();`
- `template<class T>`
- `void use(T&) {}`
- `void ConvertibleNonTrivialMoveAssign(NonTrivialMoveAssign& target, NonTrivialMoveAssign source) {`
- `void NonProfitableNonTrivialMoveAssignPointer(NonTrivialMoveAssign*& target, NonTrivialMoveAssign* source) {`
- `void ConvertibleNonTrivialMoveAssignFromLValue(NonTrivialMoveAssign& target, NonTrivialMoveAssign&& source) {`
- `void NonConvertibleNonTrivialMoveAssignAlreadyMoved(NonTrivialMoveAssign& target, NonTrivialMoveAssign source) {`
- `void NonConvertibleNonTrivialMoveAssignFromLValueAlreadyMoved(NonTrivialMoveAssign& target, NonTrivialMoveAssign&& source) {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE+1]]:12: warning: 'source' could be moved here [performance-use-std-move]`
- `message: [[@LINE+1]]:14: warning: 'source' could be moved here [performance-use-std-move]`
- `message: [[@LINE+1]]:19: warning: 'source' could be moved here [performance-use-std-move]`
- `fix: target = std::move(source);`
- `fix: global_target = std::move(source);`

## Dependencies
- Direct includes/imports: `#include <utility>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-use-std-move`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-use-std-move %t`
- Expected diagnostic assertions: 5 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
