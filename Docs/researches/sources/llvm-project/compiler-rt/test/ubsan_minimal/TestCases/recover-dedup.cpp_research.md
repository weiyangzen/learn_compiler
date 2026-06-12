# Research: sources/llvm-project/compiler-rt/test/ubsan_minimal/TestCases/recover-dedup.cpp
## Purpose
Exercises the UBSan minimal runtime for a specific undefined-behavior check, validating compact handler output and recovery/deduplication behavior where applicable.

## Important APIs and Data Structures
- Functions/callbacks: `h`, `f`, `g`, `main`.
- Special builtins/attributes/language features: `__attribute__((returns_nonnull))`, `__attribute__((noinline))`.
- Sanitizer/API surface under test: `signed-integer-overflow`, `nullability-return`, `returns-nonnull-attribute`, `recover:all`.

## Control Flow
- Lit expands 1 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 5 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<stdint.h>`, `<stdio.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`.
- Sanitizer modes exercised: `signed-integer-overflow`, `nullability-return`, `returns-nonnull-attribute`, `recover:all`.

## Integration Points
- Integrates with the minimal UBSan runtime suite, where diagnostics are intentionally terse and often matched by handler/type names rather than full rich reports.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.

## Test and Build Signals
- Primary signal is lit executing 1 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx_min_runtime -w -fsanitize=signed-integer-overflow,nullability-return,returns-nonnull-attribute -fsanitize-recover=all %s -o %t && %run %t 2>&1 | FileCheck %s`.
- FileCheck prefixes present: `CHECK`, `CHECK-NOT`.
