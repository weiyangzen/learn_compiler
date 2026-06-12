# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/TypeCheck/Function/c.c
## Purpose
Exercises UBSan function type checking for indirect calls with mismatched function signatures.

## Important APIs and Data Structures
- Functions/callbacks: `f`, `callee0`, `callee1`, `main`.
- Sanitizer/API surface under test: `function`.

## Control Flow
- Lit expands 2 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 1 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- Lit/tooling dependencies: `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `function`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.

## Test and Build Signals
- Primary signal is lit executing 2 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clang -g -fsanitize=function %s -o %t`.
- FileCheck prefixes present: `CHECK`.
