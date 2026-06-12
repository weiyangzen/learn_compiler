# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/unnecessary-copy-initialization-excluded-container-types.cpp
## Purpose
This source is a clang-tidy test asset for `performance-unnecessary-copy-initialization`. It checks local copy initializations that can be replaced by const references without changing semantics. This variant configures excluded container types so the copy-initialization check suppresses diagnostics in selected iteration contexts. The file has 87 source lines, 1 diagnostic expectation markers, 1 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-unnecessary-copy-initialization`
- Key classes/structs: `struct ViewType {`, `struct ExpensiveToCopy {`, `struct ConstInCorrectType {`
- Representative functions: `constMethod`, `positiveViewType`, `V`, `excludedViewTypeInNamespace`, `excludedViewTypeAliased`, `F`, `excludedConstIncorrectType`, `excludedConstIncorrectTypeOperator`, `excludedConstIncorrectTypeAsPointer`, `excludedConstIncorrectTypeAsPointerOperator`
Representative declarations and stubs used by the matcher include:
- `namespace ns {`
- `template <typename T>`
- `const T &view() const;`
- `void constMethod() const;`
- `const ExpensiveToCopy &secretlyMutates() const;`
- `const ExpensiveToCopy &operator[](int) const;`
- `using NSVTE = ns::ViewType<ExpensiveToCopy>;`
- `typedef ns::ViewType<ExpensiveToCopy> FewType;`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:14: warning: the const qualified variable 'O' of type 'ExpensiveToCopy const' is copy-constructed`
- `fix: const auto& O = V.view();`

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
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-unnecessary-copy-initialization %t -- -config="{CheckOptions: {performance-unnecessary-copy-initialization.ExcludedContainerTypes: 'ns::ViewType$;::ConstInCorrectType$'}}" --`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
