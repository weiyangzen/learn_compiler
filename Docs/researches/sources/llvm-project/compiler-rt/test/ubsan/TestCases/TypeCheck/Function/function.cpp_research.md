# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/TypeCheck/Function/function.cpp
## Purpose
Exercises UBSan function type checking for indirect calls with mismatched function signatures.

## Important APIs and Data Structures
- Functions/callbacks: `fnShared`, `getShared`, `fnHidden`, `getHidden`, `fnPrivate`, `getPrivate`, `f`, `g`, `make_valid_call`, `make_invalid_call`, `f1`, `f2`, `... 3 more omitted for brevity.`.
- Types/classes/enums: `Shared`, `__attribute__`, `Private`.
- Special builtins/attributes/language features: `__attribute__((visibility("hidden"))`.
- Sanitizer/API surface under test: `function`.

## Control Flow
- Lit expands 5 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- Preprocessor branches select cases for macros such as `SHARED_LIB`, allowing one source to cover multiple runtime scenarios.
- `CHECK` comments encode 9 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<stdint.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `env`, `mkdir`, `cd`.
- Sanitizer modes exercised: `function`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Line-sensitive FileCheck expectations can break when statements or comments move.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.

## Test and Build Signals
- Primary signal is lit executing 5 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `mkdir -p %t.dir && cd %t.dir`.
- FileCheck prefixes present: `CHECK`, `CHECK-NOT`, `CHECK-NEXT`.
