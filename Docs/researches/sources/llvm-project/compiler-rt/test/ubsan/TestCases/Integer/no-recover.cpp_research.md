# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Integer/no-recover.cpp
## Purpose
Exercises UBSan integer sanitizer checks for overflow, division, shift, recovery, or `_BitInt` behavior using targeted arithmetic expressions and FileCheck diagnostics.

## Important APIs and Data Structures
- Functions/callbacks: `main`.
- Sanitizer/API surface under test: `unsigned-integer-overflow`, `no-recover:all`, `recover:unsigned-integer-overflow`, `no-recover:unsigned-integer-overflow`.

## Control Flow
- Lit expands 6 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.

## Dependencies
- C/C++ includes: `<stdint.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`, `env`.
- Sanitizer modes exercised: `unsigned-integer-overflow`, `no-recover:all`, `recover:unsigned-integer-overflow`, `no-recover:unsigned-integer-overflow`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- The main risk is overfitting to current compiler-rt diagnostic formatting or to target-specific behavior not expressed in the lit directives.

## Test and Build Signals
- Primary signal is lit executing 6 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -fsanitize=unsigned-integer-overflow %s -o %t && %run %t 2>&1 | FileCheck %s --check-prefix=RECOVER`.
