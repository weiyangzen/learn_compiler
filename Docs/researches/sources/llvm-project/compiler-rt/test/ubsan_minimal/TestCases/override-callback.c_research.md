# Research: sources/llvm-project/compiler-rt/test/ubsan_minimal/TestCases/override-callback.c
## Purpose
Exercises the UBSan minimal runtime for a specific undefined-behavior check, validating compact handler output and recovery/deduplication behavior where applicable.

## Important APIs and Data Structures
- Functions/callbacks: `__ubsan_report_error`, `__ubsan_report_error_fatal`, `main`.
- Sanitizer/API surface under test: `implicit-integer-sign-change`, `no-recover:all`.

## Control Flow
- Lit expands 4 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- Preprocessor branches select cases for macros such as `PRESERVE`, `__aarch64__`, `OVERRIDE`, allowing one source to cover multiple runtime scenarios.
- `CHECK` comments encode 1 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<stdint.h>`, `<stdio.h>`, `<stdlib.h>`.
- Lit/tooling dependencies: `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `implicit-integer-sign-change`, `no-recover:all`.

## Integration Points
- Integrates with the minimal UBSan runtime suite, where diagnostics are intentionally terse and often matched by handler/type names rather than full rich reports.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.

## Test and Build Signals
- Primary signal is lit executing 4 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clang_min_runtime -fsanitize=implicit-integer-sign-change                                                  %s -o %t &&             %run %t 2>&1 | FileCheck %s`.
- FileCheck prefixes present: `CHECK`.
