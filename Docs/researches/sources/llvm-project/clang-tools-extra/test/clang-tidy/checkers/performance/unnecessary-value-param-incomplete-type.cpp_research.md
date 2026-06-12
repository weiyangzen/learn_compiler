# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/unnecessary-value-param-incomplete-type.cpp
## Purpose
This source is a clang-tidy test asset for `performance-unnecessary-value-param`. It checks parameters passed by value when a const reference or explicit move would avoid unnecessary copies. This negative variant ensures an incomplete parameter type emits the compiler error without the checker adding unsafe fixes. The file has 9 source lines, 1 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-unnecessary-value-param`
- Key classes/structs: `struct IncompleteType;`
- Representative functions: `NegativeForIncompleteType`
Representative declarations and stubs used by the matcher include:
- `void NegativeForIncompleteType(IncompleteType I) {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:47: error: variable has incomplete type 'IncompleteType' [clang-diagnostic-error]`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-unnecessary-value-param`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. This checker is sensitive to ABI-facing signatures, template instantiation, delayed parsing, include insertion, and move-vs-reference fix-it selection.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-unnecessary-value-param %t -- -fix-errors`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
