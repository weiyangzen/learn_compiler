# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/inefficient-vector-operation-vectorlike-classes.cpp
## Purpose
This source is a clang-tidy test asset for `performance-inefficient-vector-operation`. It checks loops that repeatedly grow vector-like containers without reserving capacity first. This variant configures custom vector-like class names and methods instead of relying only on `std::vector`. The file has 59 source lines, 3 diagnostic expectation markers, 3 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-inefficient-vector-operation`
- Key classes/structs: `class VectorLikePushBackBase {`, `class VectorLikeInheritedPushBack : public VectorLikePushBackBase {`, `class VectorLikeDirectPushBack {`, `class VectorLikeEmplaceBackBase {`, `class VectorLikeInheritedEmplaceBack : public VectorLikeEmplaceBackBase {`
- Representative functions: `push_back`, `reserve`, `emplace_back`, `testVectorLikeClasses`
Representative declarations and stubs used by the matcher include:
- `void push_back(int) {}`
- `void reserve(int);`
- `void reserve(int) {}`
- `void emplace_back(int) {}`
- `void testVectorLikeClasses() {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:7: warning: 'push_back' is called inside a loop; consider pre-allocating the container capacity before the loop`
- `message: :[[@LINE-1]]:7: warning: 'emplace_back' is called inside a loop; consider pre-allocating the container capacity before the loop`
- `fix: inheritedPushBackVector.reserve(100);`
- `fix: directPushBackVector.reserve(100);`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-inefficient-vector-operation`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-inefficient-vector-operation %t -- \`; `-config='{CheckOptions: \`; `{performance-inefficient-vector-operation.VectorLikeClasses: \`; `"VectorLikeInheritedPushBack;VectorLikeDirectPushBack;VectorLikeInheritedEmplaceBack"}}'`
- Expected diagnostic assertions: 2 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
