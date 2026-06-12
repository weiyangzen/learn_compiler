# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/inefficient-string-concatenation.cpp
## Purpose
This source is a clang-tidy test asset for `performance-inefficient-string-concatenation`. It checks chained string concatenations that allocate avoidable temporary strings and should be expressed as append or `operator+=` operations. The file has 42 source lines, 8 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-inefficient-string-concatenation`
- Representative functions: `f`, `g`, `main`
Representative declarations and stubs used by the matcher include:
- `void f(std::string) {}`
- `int main() {`
- `auto myautostr1 = mystr1;`
- `auto myautostr2 = mystr2;`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:23: warning: string concatenation results in allocation of unnecessary temporary strings; consider using 'operator+=' or 'string::append()' instead`
- `message: :[[@LINE-1]]:5: warning: string concatenation`
- `message: :[[@LINE-1]]:30: warning: string concatenation`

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
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-inefficient-string-concatenation %t`
- Expected diagnostic assertions: 5 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
