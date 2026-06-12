# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/portability/simd-intrinsics-ppc.cpp
## Purpose
This source is a clang-tidy test asset for `portability-simd-intrinsics`. It checks architecture-specific SIMD intrinsic calls and recognizes configured suggestion policy. This PowerPC variant validates detection of a PowerPC intrinsic without replacement suggestions. The file has 23 source lines, 1 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `portability-simd-intrinsics`
- Representative functions: `vec_add`, `PPC`
Representative declarations and stubs used by the matcher include:
- `void PPC() {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-3]]:3: warning: 'vec_add' is a non-portable powerpc64le intrinsic function [portability-simd-intrinsics]`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on preprocessor include classification, target syntax support, or portability checker options.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `portability-simd-intrinsics`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy -std=c++11-or-later %s portability-simd-intrinsics %t -- \`; `-config='{CheckOptions: {\`; `portability-simd-intrinsics.Suggest: false \`; `}}' -- -target ppc64le -maltivec`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
