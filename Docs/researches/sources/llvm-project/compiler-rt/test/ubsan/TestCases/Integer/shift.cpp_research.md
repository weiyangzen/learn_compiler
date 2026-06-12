# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Integer/shift.cpp
## Purpose
Exercises UBSan integer sanitizer checks for overflow, division, shift, recovery, or `_BitInt` behavior using targeted arithmetic expressions and FileCheck diagnostics.

## Important APIs and Data Structures
- Functions/callbacks: `main`.
- Sanitizer/API surface under test: `shift-base`, `no-recover:shift`, `shift`, `shift-exponent`.

## Control Flow
- Lit expands 16 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- Preprocessor branches select cases for macros such as `LSH_OVERFLOW`, `TOO_LOW`, `TOO_HIGH`, allowing one source to cover multiple runtime scenarios.
- `CHECK` comments encode 3 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<stdint.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `shift-base`, `no-recover:shift`, `shift`, `shift-exponent`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Line-sensitive FileCheck expectations can break when statements or comments move.

## Test and Build Signals
- Primary signal is lit executing 16 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -DLSH_OVERFLOW -DOP='<<' -fsanitize=shift-base -fno-sanitize-recover=shift %s -o %t1 && not %run %t1 2>&1 | FileCheck %s --check-prefix=CHECK-LSH_OVERFLOW`.
- FileCheck prefixes present: `CHECK-LSH_OVERFLOW`, `CHECK-TOO_LOW`, `CHECK-TOO_HIGH`.
