# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/portability/simd-intrinsics-x86.cpp
## Purpose
This source is a clang-tidy test asset for `portability-simd-intrinsics`. It checks architecture-specific SIMD intrinsic calls and recognizes configured suggestion policy. This x86 variant validates detection of an x86 intrinsic while leaving similar fake names untouched. The file has 35 source lines, 1 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `portability-simd-intrinsics`
- Representative functions: `__attribute__`, `_mm_add_epi32`, `_mm256_load_pd`, `_mm256_store_pd`, `_mm_add_fake`, `X86`
Representative declarations and stubs used by the matcher include:
- `typedef long long __m128i __attribute__((vector_size(16)));`
- `typedef double __m256 __attribute__((vector_size(32)));`
- `void _mm256_store_pd(double *, __m256);`
- `int _mm_add_fake(int, int);`
- `void X86() {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-3]]:3: warning: '_mm_add_epi32' is a non-portable x86_64 intrinsic function [portability-simd-intrinsics]`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on preprocessor include classification, target syntax support, or portability checker options.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `portability-simd-intrinsics`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy -std=c++11-or-later %s portability-simd-intrinsics %t -- \`; `-config='{CheckOptions: { \`; `portability-simd-intrinsics.Suggest: false \`; `}}' -- -target x86_64`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
