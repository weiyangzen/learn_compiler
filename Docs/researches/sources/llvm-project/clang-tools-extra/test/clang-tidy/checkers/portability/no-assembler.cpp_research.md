# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/portability/no-assembler.cpp
## Purpose
This source is a clang-tidy test asset for `portability-no-assembler`. It checks inline assembler and asm labels that are non-portable or unsuitable for safety-critical code. The file has 12 source lines, 3 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `portability-no-assembler`
- Representative functions: `asm`, `f`
Representative declarations and stubs used by the matcher include:
- `static int s asm("spam");`
- `void f() {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:1: warning: do not use inline assembler in safety-critical code [portability-no-assembler]`
- `message: :[[@LINE-1]]:12: warning: do not use inline assembler in safety-critical code [portability-no-assembler]`
- `message: :[[@LINE-1]]:3: warning: do not use inline assembler in safety-critical code [portability-no-assembler]`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on preprocessor include classification, target syntax support, or portability checker options.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `portability-no-assembler`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s portability-no-assembler %t`
- Expected diagnostic assertions: 3 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
