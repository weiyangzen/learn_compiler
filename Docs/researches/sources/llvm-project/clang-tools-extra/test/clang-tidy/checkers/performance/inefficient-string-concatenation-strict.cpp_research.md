# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/inefficient-string-concatenation-strict.cpp
## Purpose
This source is a clang-tidy test asset for `performance-inefficient-string-concatenation`. It checks chained string concatenations that allocate avoidable temporary strings and should be expressed as append or `operator+=` operations. This strict-mode variant broadens string-concatenation detection into call arguments and nested concatenation expressions. The file has 16 source lines, 2 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-inefficient-string-concatenation`
- Representative functions: `f`, `main`
Representative declarations and stubs used by the matcher include:
- `void f(std::string) {}`
- `int main() {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:3: warning: string concatenation results in allocation of unnecessary temporary strings; consider using 'operator+=' or 'string::append()' instead [performance-inefficient-string-concatenation]`
- `message: :[[@LINE-1]]:21: warning: string concatenation results in allocation of unnecessary temporary strings; consider using 'operator+=' or 'string::append()' instead`

## Dependencies
- Direct includes/imports: `#include <string>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-inefficient-string-concatenation`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-inefficient-string-concatenation %t -- \`; `-config="{CheckOptions: {performance-inefficient-string-concatenation.StrictMode: true}}"`
- Expected diagnostic assertions: 2 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
