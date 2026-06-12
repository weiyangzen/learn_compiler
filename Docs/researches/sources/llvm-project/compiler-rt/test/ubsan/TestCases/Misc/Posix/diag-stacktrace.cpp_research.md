# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Misc/Posix/diag-stacktrace.cpp
## Purpose
Exercises POSIX-specific UBSan runtime integration such as stack traces, options, static linking, signals, or suppressions.

## Important APIs and Data Structures
- Functions/callbacks: `main`, `f`, `g`, `h`.
- Special builtins/attributes/language features: `__attribute__((noinline))`.
- Sanitizer/API surface under test: `return`.

## Control Flow
- Lit expands 6 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 5 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`, `env`.
- Sanitizer modes exercised: `return`.
- Unsupported targets/features: `target=thumb{{.*}}`, `android`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.

## Test and Build Signals
- Primary signal is lit executing 6 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -Wno-error=return-type -fsanitize=return %gmlt -O2 -fno-omit-frame-pointer -fasynchronous-unwind-tables %s -o %t`.
- FileCheck prefixes present: `CHECK`, `CHECK-NEXT`.
- Lit unsupported markers: `target=thumb{{.*}}`, `android`.
