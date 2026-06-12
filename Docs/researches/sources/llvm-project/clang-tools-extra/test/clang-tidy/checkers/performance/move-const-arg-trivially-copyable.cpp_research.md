# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/move-const-arg-trivially-copyable.cpp
## Purpose
This source is a clang-tidy test asset for `performance-move-const-arg`. It checks ineffective uses of `std::move`, including moves from const objects, trivially copyable values, or expressions passed to const-reference parameters. This option variant disables trivially-copyable move diagnostics and leaves const-reference argument diagnostics active. The file has 79 source lines, 1 diagnostic expectation markers, 1 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-move-const-arg`
- Key classes/structs: `class NoMoveSemantics {`, `struct TriviallyCopyable {`, `class MoveSemantics {`, `class function<Result(Args...)> {`
- Representative functions: `callByConstRef`, `moveToConstReferencePositives`, `f`, `g`, `fmovable`, `lambda1`, `operator`, `functionInvocation`, `lambda2`
Representative declarations and stubs used by the matcher include:
- `void callByConstRef(const NoMoveSemantics &);`
- `void callByConstRef(int i, const NoMoveSemantics &);`
- `void moveToConstReferencePositives() {`
- `int i;`
- `void f(TriviallyCopyable) {}`
- `void g() {`
- `void fmovable(MoveSemantics);`
- `void lambda1() {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:18:  warning: passing result of std::move() as a const reference argument; no move will actually happen [performance-move-const-arg]`
- `fix: callByConstRef(obj);`

## Dependencies
- Direct includes/imports: `#include <utility>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-move-const-arg`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. The test must distinguish genuinely useless moves from moves that preserve overload resolution or ownership transfer semantics.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-move-const-arg %t -- \`; `-config='{CheckOptions: \`; `{performance-move-const-arg.CheckTriviallyCopyableMove: false}}'`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
