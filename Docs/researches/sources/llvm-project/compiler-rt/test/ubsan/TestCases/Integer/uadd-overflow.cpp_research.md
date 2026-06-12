# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Integer/uadd-overflow.cpp
## Purpose
Exercises UBSan integer sanitizer checks for overflow, division, shift, recovery, or `_BitInt` behavior using targeted arithmetic expressions and FileCheck diagnostics.

## Important APIs and Data Structures
- Functions/callbacks: `main`.
- Sanitizer/API surface under test: `unsigned-integer-overflow`.

## Control Flow
- Lit expands 3 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- Preprocessor branches select cases for macros such as `ADD_I32`, `ADD_I64`, `ADD_I128`, `__SIZEOF_INT128__`, allowing one source to cover multiple runtime scenarios.
- `CHECK` comments encode 3 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<stdint.h>`, `<stdio.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`.
- Sanitizer modes exercised: `unsigned-integer-overflow`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Line-sensitive FileCheck expectations can break when statements or comments move.

## Test and Build Signals
- Primary signal is lit executing 3 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -DADD_I32 -fsanitize=unsigned-integer-overflow %s -o %t1 && %run %t1 2>&1 | FileCheck %s --check-prefix=CHECK-ADD_I32`.
- FileCheck prefixes present: `CHECK-ADD_I32`, `CHECK-ADD_I64`, `CHECK-ADD_I128`.
