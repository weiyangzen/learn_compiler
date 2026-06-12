# Research: sources/llvm-project/compiler-rt/test/ubsan_minimal/TestCases/local_bounds.cpp
## Purpose
Exercises the UBSan minimal runtime for a specific undefined-behavior check, validating compact handler output and recovery/deduplication behavior where applicable.

## Important APIs and Data Structures
- Functions/callbacks: `main`, `init`.
- Types/classes/enums: `S`.
- Special builtins/attributes/language features: `__attribute__((noinline))`, `__attribute__((noinline, no_sanitize("memory"))`.
- Sanitizer/API surface under test: `local-bounds`, `recover:local-bounds`.

## Control Flow
- Lit expands 4 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 1 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `local-bounds`, `recover:local-bounds`.

## Integration Points
- Integrates with the minimal UBSan runtime suite, where diagnostics are intentionally terse and often matched by handler/type names rather than full rich reports.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.

## Test and Build Signals
- Primary signal is lit executing 4 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx_min_runtime -fsanitize=local-bounds %s -O3 -o %t && %run %t 1`.
- FileCheck prefixes present: `CHECK`.
