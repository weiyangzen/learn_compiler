# Research: sources/llvm-project/compiler-rt/test/ubsan_minimal/TestCases/icall.c
## Purpose
Exercises the UBSan minimal runtime for a specific undefined-behavior check, validating compact handler output and recovery/deduplication behavior where applicable.

## Important APIs and Data Structures
- Functions/callbacks: `f`, `main`.
- Sanitizer/API surface under test: `cfi-icall`, `recover:cfi-icall`.

## Control Flow
- Lit expands 2 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 1 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- Lit/tooling dependencies: `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `cfi-icall`, `recover:cfi-icall`.
- Required lit features: `lld-available, cfi`.

## Integration Points
- Integrates with the minimal UBSan runtime suite, where diagnostics are intentionally terse and often matched by handler/type names rather than full rich reports.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.

## Test and Build Signals
- Primary signal is lit executing 2 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clang_min_runtime -fsanitize=cfi-icall -fno-sanitize-trap=cfi-icall                              -fuse-ld=lld -flto -fvisibility=hidden %s -o %t && not --crash %run %t 2>&1 | FileCheck %s`.
- FileCheck prefixes present: `CHECK`.
- Lit requires: `lld-available, cfi`.
