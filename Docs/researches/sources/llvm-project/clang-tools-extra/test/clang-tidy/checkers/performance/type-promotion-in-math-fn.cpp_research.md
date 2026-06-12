# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/type-promotion-in-math-fn.cpp
## Purpose
This source is a clang-tidy test asset for `performance-type-promotion-in-math-fn`. It checks math function calls where float operands are promoted to double and should call the float-specific overload. The file has 316 source lines, 63 diagnostic expectation markers, 64 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-type-promotion-in-math-fn`
- Representative functions: `acos`, `acosh`, `asin`, `asinh`, `atan2`, `atan`, `atanh`, `cbrt`, `ceil`, `copysign`
Representative declarations and stubs used by the matcher include:
- `double acos(double);`
- `double acosh(double);`
- `double asin(double);`
- `double asinh(double);`
- `double atan2(double, double);`
- `double atan(double);`
- `double atanh(double);`
- `double cbrt(double);`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:3: warning: call to 'acos' promotes float to double [performance-type-promotion-in-math-fn]`
- `message: :[[@LINE-1]]:3: warning: call to 'acosh'`
- `message: :[[@LINE-1]]:3: warning: call to 'asin'`
- `fix: #include <cmath>`
- `fix: std::acos(a);`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-type-promotion-in-math-fn`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-type-promotion-in-math-fn %t`
- Expected diagnostic assertions: 8 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
