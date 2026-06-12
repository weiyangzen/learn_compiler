# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/no-int-to-ptr.cpp
## Purpose
This source is a clang-tidy test asset for `performance-no-int-to-ptr`. It checks integer-to-pointer conversions that pessimistically hide provenance and block optimizer assumptions. The file has 22 source lines, 2 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-no-int-to-ptr`
- Representative declarations: `void *t0(long long int x) {`, `void *t1(int x) {`, `void *t3(long long int x) {`
Representative declarations and stubs used by the matcher include:
- `void *t0(long long int x) {`
- `void *t1(int x) {`
- `void *t3(long long int x) {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:10: warning: integer to pointer cast pessimizes optimization opportunities [performance-no-int-to-ptr]`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-no-int-to-ptr`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-no-int-to-ptr %t`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
