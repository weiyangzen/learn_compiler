# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Integer/bit-int-pass.c
## Purpose
Exercises UBSan integer sanitizer checks for overflow, division, shift, recovery, or `_BitInt` behavior using targeted arithmetic expressions and FileCheck diagnostics.

## Important APIs and Data Structures
- Functions/callbacks: `nullability_arg`, `nullability_assign`, `main`.
- Special builtins/attributes/language features: `_BitInt`, `__attribute__((no_sanitize("address"))`, `__attribute__((no_sanitize("memory"))`, `__attribute__((nonnull))`.
- Sanitizer/API surface under test: `alignment`, `array-bounds`, `bool`, `float-cast-overflow`, `implicit-integer-sign-change`, `implicit-signed-integer-truncation`, `implicit-unsigned-integer-truncation`, `integer-divide-by-zero`, `nonnull-attribute`, `null`, `nullability-arg`, `nullability-assign`, `... 10 more omitted for brevity.`.

## Control Flow
- Lit expands 1 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 1 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<stdint.h>`, `<stdio.h>`.
- Lit/tooling dependencies: `%clang`, `%run`, `FileCheck`.
- Sanitizer modes exercised: `alignment`, `array-bounds`, `bool`, `float-cast-overflow`, `implicit-integer-sign-change`, `implicit-signed-integer-truncation`, `implicit-unsigned-integer-truncation`, `integer-divide-by-zero`, `nonnull-attribute`, `null`, `... 12 more omitted for brevity.`.
- Required lit features: `x86_64-target-arch`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- Plain `char` signedness and target integer widths can affect diagnostic spelling, so patterns often use regexes to remain portable.

## Test and Build Signals
- Primary signal is lit executing 1 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clang -Wno-constant-conversion -Wno-array-bounds -Wno-division-by-zero -Wno-shift-negative-value -Wno-shift-count-negative -Wno-int-to-pointer-cast -O0 -fsanitize=alignment,array-bounds,bool,float-cast-overflow,implicit...`.
- FileCheck prefixes present: `CHECK-NOT`.
- Lit requires: `x86_64-target-arch`.
