# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Integer/div-zero.cpp
## Purpose
Exercises UBSan integer sanitizer checks for overflow, division, shift, recovery, or `_BitInt` behavior using targeted arithmetic expressions and FileCheck diagnostics.

## Important APIs and Data Structures
- Functions/callbacks: `main`.
- Sanitizer/API surface under test: `integer-divide-by-zero`, `float-divide-by-zero`.

## Control Flow
- Lit expands 4 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- Preprocessor branches select cases for macros such as `__SIZEOF_INT128__`, allowing one source to cover multiple runtime scenarios.
- `CHECK` comments encode 1 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`.
- Sanitizer modes exercised: `integer-divide-by-zero`, `float-divide-by-zero`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Line-sensitive FileCheck expectations can break when statements or comments move.

## Test and Build Signals
- Primary signal is lit executing 4 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -fsanitize=integer-divide-by-zero -DDIVIDEND=0 %s -o %t && %run %t 2>&1 | FileCheck %s`.
- FileCheck prefixes present: `CHECK`.
