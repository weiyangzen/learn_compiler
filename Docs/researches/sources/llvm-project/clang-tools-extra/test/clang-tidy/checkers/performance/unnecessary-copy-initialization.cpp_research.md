# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/unnecessary-copy-initialization.cpp
## Purpose
This source is a clang-tidy test asset for `performance-unnecessary-copy-initialization`. It checks local copy initializations that can be replaced by const references without changing semantics. The file has 940 source lines, 78 diagnostic expectation markers, 81 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-unnecessary-copy-initialization`
- Key classes/structs: `struct Iterator {`, `struct ConstIterator {`, `struct ExpensiveToCopyType {`, `struct Container {`, `struct TrivialToCopyType {`, `struct WeirdCopyCtorType {`, `struct NegativeConstructor {`, `class Element {};`, `class function;`, `class function<R(ArgTypes...)> {`
- Representative functions: `referenceWithAlias`, `nonConstMethod`, `constMethod`, `int`, `empty`, `begin`, `end`, `at`, `mutate`, `useAsConstPointer`
- Preprocessor entries: `#define UNNECESSARY_COPY_INIT_IN_MACRO_BODY(TYPE)                              \`, `#define UNNECESSARY_COPY_INIT_IN_MACRO_ARGUMENT(ARGUMENT) ARGUMENT`
Representative declarations and stubs used by the matcher include:
- `template <typename T>`
- `void operator++();`
- `bool operator!=(const Iterator &) const;`
- `typedef const T &const_reference;`
- `const T &operator*() const;`
- `bool operator!=(const ConstIterator &) const;`
- `const ExpensiveToCopyType &reference() const;`
- `using ConstRef = const ExpensiveToCopyType &;`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:14: warning: the const qualified variable 'AutoAssigned' of type 'const ExpensiveToCopyType' is copy-constructed from a const reference; consider making it a const reference [performance-unnecessary-copy-initialization]`
- `message: [[@LINE-1]]:14: warning: the const qualified variable 'AutoCopyConstructed'`
- `message: [[@LINE-1]]:29: warning: the const qualified variable 'VarAssigned'`
- `fix: const auto& AutoAssigned = ExpensiveTypeReference();`
- `fix: const auto& AutoCopyConstructed(ExpensiveTypeReference());`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-unnecessary-copy-initialization`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. This checker is especially sensitive to constness, lifetime extension, container exclusion options, and mutation through aliases.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy -std=c++17-or-later %s performance-unnecessary-copy-initialization %t`
- Expected diagnostic assertions: 8 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
