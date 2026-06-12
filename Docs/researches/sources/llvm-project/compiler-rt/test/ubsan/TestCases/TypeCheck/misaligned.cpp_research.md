# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/TypeCheck/misaligned.cpp
## Purpose
Exercises UBSan type-check instrumentation for null, misaligned, object-size, or dynamic type misuse scenarios.

## Important APIs and Data Structures
- Functions/callbacks: `f`, `main`.
- Types/classes/enums: `S`, `T`.
- Special builtins/attributes/language features: `__attribute__((aligned(8))`.
- Sanitizer/API surface under test: `alignment`, `no-recover:alignment`.

## Control Flow
- Lit expands 14 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 40 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<new>`, `<string.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`, `env`.
- Sanitizer modes exercised: `alignment`, `no-recover:alignment`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Line-sensitive FileCheck expectations can break when statements or comments move.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.

## Test and Build Signals
- Primary signal is lit executing 14 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx %gmlt -fsanitize=alignment %s -O3 -o %t`.
- FileCheck prefixes present: `CHECK-LOAD`, `CHECK-MEMCPY-LOAD`, `CHECK-MEMCPY-STORE`, `CHECK-REFERENCE`, `CHECK-MEMBER`, `CHECK-MEMFUN`, `CHECK-NEW`, `CHECK-UPCAST`, `CHECK-STACK-LOAD`, `CHECK-STORE`, `CHECK-WILD`, `CHECK-LOAD-NEXT`, `... 9 more omitted for brevity.`.
