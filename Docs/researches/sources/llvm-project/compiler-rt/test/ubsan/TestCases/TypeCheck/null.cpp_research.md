# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/TypeCheck/null.cpp
## Purpose
Exercises UBSan type-check instrumentation for null, misaligned, object-size, or dynamic type misuse scenarios.

## Important APIs and Data Structures
- Functions/callbacks: `f`, `v`, `main`.
- Types/classes/enums: `S`, `T`, `U`.
- Sanitizer/API surface under test: `null`, `no-recover:null`.

## Control Flow
- Lit expands 8 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 7 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `null`, `no-recover:null`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Line-sensitive FileCheck expectations can break when statements or comments move.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.

## Test and Build Signals
- Primary signal is lit executing 8 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -fsanitize=null -fno-sanitize-recover=null %s -O3 -o %t`.
- FileCheck prefixes present: `CHECK-LOAD`, `CHECK-STORE`, `CHECK-REFERENCE`, `CHECK-MEMBER`, `CHECK-MEMFUN`, `CHECK-VCALL`, `CHECK-VCALL2`.
