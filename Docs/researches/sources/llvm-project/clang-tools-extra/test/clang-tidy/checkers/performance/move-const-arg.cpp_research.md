# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/move-const-arg.cpp
## Purpose
This source is a clang-tidy test asset for `performance-move-const-arg`. It checks ineffective uses of `std::move`, including moves from const objects, trivially copyable values, or expressions passed to const-reference parameters. The file has 589 source lines, 84 diagnostic expectation markers, 22 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-move-const-arg`
- Key classes/structs: `class A {`, `struct TriviallyCopyable {`, `class NoMoveSemantics {`, `class MoveSemantics {`, `class MoveOnly {`, `class function<Result(Args...)> {`, `struct Tmp {`, `struct NonMoveConstructable {`, `struct NonMoveAssignable {`, `struct NonMoveable {`
- Representative functions: `f`, `g`, `f1`, `f2`, `f4`, `f4_a`, `f5`, `f5_a`, `f6`, `f7`
- Preprocessor entries: `#define M1(x) x`, `#define M2(x) std::move(x)`, `#define M3(T, obj)            \`, `#define CALL(func) (func)()`
Representative declarations and stubs used by the matcher include:
- `using AlsoA = A;`
- `int i;`
- `using TrivialAlias = TriviallyCopyable;`
- `void f(TriviallyCopyable) {}`
- `void g() {`
- `int f1() {`
- `int f2(int x2) {`
- `int *f3(int *x3) {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:5: warning: std::move of the variable 'obj' of the trivially-copyable type 'TriviallyCopyable' has no effect; remove std::move() [performance-move-const-arg]`
- `message: :[[@LINE-1]]:5: warning: std::move of the variable 'obj2' of the trivially-copyable type 'TrivialAlias' (aka 'TriviallyCopyable') has no effect; remove std::move() [performance-move-const-arg]`
- `message: :[[@LINE-1]]:10: warning: std::move of the expression of the trivially-copyable type 'int' has no effect; remove std::move() [performance-move-const-arg]`
- `fix: f(obj);`
- `fix: f(obj2);`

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
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-move-const-arg %t`
- Expected diagnostic assertions: 8 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
