# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Misc/nonnull-arg.cpp
## Purpose
Exercises a miscellaneous UBSan check or runtime facility, covering diagnostics outside the integer, pointer, and type-check subdirectories.

## Important APIs and Data Structures
- Functions/callbacks: `C`, `value`, `method`, `main`, `func`, `variadic`.
- Types/classes/enums: `C`.
- Special builtins/attributes/language features: `__attribute__((nonnull))`, `__attribute__((nonnull(2))`.
- Sanitizer/API surface under test: `nonnull-attribute`, `no-recover:all`.

## Control Flow
- Lit expands 9 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.

## Dependencies
- C/C++ includes: `<stdarg.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `nonnull-attribute`, `no-recover:all`.
- Required lit features: `stable-runtime`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.

## Test and Build Signals
- Primary signal is lit executing 9 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -fsanitize=nonnull-attribute -fno-sanitize-recover=all %s -O3 -o %t`.
- Lit requires: `stable-runtime`.
