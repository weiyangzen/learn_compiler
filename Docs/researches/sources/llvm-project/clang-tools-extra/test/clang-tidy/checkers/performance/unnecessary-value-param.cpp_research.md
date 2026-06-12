# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/unnecessary-value-param.cpp
## Purpose
This source is a clang-tidy test asset for `performance-unnecessary-value-param`. It checks parameters passed by value when a const reference or explicit move would avoid unnecessary copies. The file has 366 source lines, 27 diagnostic expectation markers, 35 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-unnecessary-value-param`
- Key classes/structs: `struct ExpensiveToCopyType {`, `class SomewhatTrivial {`, `struct MoveOnlyType {`, `struct ExpensiveMovableType {`, `struct PositiveConstValueConstructor {`, `struct PositiveValueUnusedConstructor {`, `struct PositiveValueCopiedConstructor {`, `struct PositiveValueMovableConstructor {`, `struct NegativeValueMovedConstructor {`, `struct Container {`
- Representative functions: `constReference`, `nonConstMethod`, `mutate`, `useAsConstReference`, `useByValue`, `begin`, `end`, `constMethod`, `positiveExpensiveConstValue`, `positiveExpensiveValue`
- Preprocessor entries: `#define UNNECESSARY_VALUE_PARAM_IN_MACRO_BODY()         \`, `#define UNNECESSARY_VALUE_PARAM_IN_MACRO_ARGUMENT(ARGUMENT)     \`
Representative declarations and stubs used by the matcher include:
- `const ExpensiveToCopyType & constReference() const {`
- `void nonConstMethod();`
- `void mutate(ExpensiveToCopyType &);`
- `void mutate(ExpensiveToCopyType *);`
- `void useAsConstReference(const ExpensiveToCopyType &);`
- `void useByValue(ExpensiveToCopyType);`
- `template <class T> class Vector {`
- `using iterator = T*;`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:60: warning: the const qualified parameter 'Obj' of type 'const ExpensiveToCopyType' is copied for each invocation; consider making it a reference [performance-unnecessary-value-param]`
- `message: [[@LINE-1]]:49: warning: the parameter 'Obj' of type 'ExpensiveToCopyType'  is copied for each invocation but only used as a const reference; consider making it a const reference [performance-unnecessary-value-param]`
- `message: [[@LINE-1]]:49: warning: the parameter 'V' of type 'Vector<ExpensiveToCopyType>' is copied for each invocation but only used as a const reference; consider making it a const reference [performance-unnecessary-value-param]`
- `fix: #include <utility>`
- `fix: void positiveExpensiveConstValue(const ExpensiveToCopyType& Obj);`

## Dependencies
- Direct includes/imports: `#include <utility>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-unnecessary-value-param`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. This checker is sensitive to ABI-facing signatures, template instantiation, delayed parsing, include insertion, and move-vs-reference fix-it selection.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-unnecessary-value-param %t -- -- -fno-delayed-template-parsing`
- Expected diagnostic assertions: 8 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
