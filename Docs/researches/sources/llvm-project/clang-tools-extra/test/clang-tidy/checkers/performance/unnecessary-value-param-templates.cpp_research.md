# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/unnecessary-value-param-templates.cpp
## Purpose
This source is a clang-tidy test asset for `performance-unnecessary-value-param`. It checks parameters passed by value when a const reference or explicit move would avoid unnecessary copies. This template-heavy variant verifies diagnostics and fix-its for instantiated templates, specializations, and non-instantiated templates. The file has 129 source lines, 15 diagnostic expectation markers, 11 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-unnecessary-value-param`
- Key classes/structs: `struct ExpensiveToCopyType {`
- Representative functions: `templateWithNonTemplatizedParameter`, `instantiatedWithExpensiveValue`, `templateWithNonTemplatizedParameterCheapTemplate`, `instantiatedWithCheapValue`, `nonInstantiatedTemplateWithConstValue`, `nonInstantiatedTemplateWithNonConstValue`, `instantiatedTemplateSpecialization`, `instantiatedTemplateWithConstValue`, `instantiatedConstValue`, `instantiatedTemplateWithNonConstValue`
Representative declarations and stubs used by the matcher include:
- `template <typename T> void templateWithNonTemplatizedParameter(const ExpensiveToCopyType S, T V) {`
- `void instantiatedWithExpensiveValue() {`
- `templateWithNonTemplatizedParameter(`
- `templateWithNonTemplatizedParameter(ExpensiveToCopyType(), 5);`
- `template <typename T> void templateWithNonTemplatizedParameterCheapTemplate(const ExpensiveToCopyType S, T V) {`
- `void instantiatedWithCheapValue() {`
- `templateWithNonTemplatizedParameterCheapTemplate(ExpensiveToCopyType(), 5);`
- `template <typename T> void nonInstantiatedTemplateWithConstValue(const T S) {}`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:90: warning: the const qualified parameter 'S'`
- `message: [[@LINE-2]]:95: warning: the parameter 'V'`
- `message: [[@LINE-1]]:103: warning: the const qualified parameter 'S'`
- `fix: template <typename T> void templateWithNonTemplatizedParameter(const ExpensiveToCopyType& S, const T& V) {`
- `fix: template <typename T> void templateWithNonTemplatizedParameterCheapTemplate(const ExpensiveToCopyType& S, T V) {`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-unnecessary-value-param`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. This checker is sensitive to ABI-facing signatures, template instantiation, delayed parsing, include insertion, and move-vs-reference fix-it selection.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy  -std=c++14-or-later %s performance-unnecessary-value-param %t`
- Expected diagnostic assertions: 8 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
