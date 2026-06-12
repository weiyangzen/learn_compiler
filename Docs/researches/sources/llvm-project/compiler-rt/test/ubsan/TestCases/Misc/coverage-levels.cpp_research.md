# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Misc/coverage-levels.cpp
## Purpose
Exercises a miscellaneous UBSan check or runtime facility, covering diagnostics outside the integer, pointer, and type-check subdirectories.

## Important APIs and Data Structures
- Functions/callbacks: `main`.
- Sanitizer/API surface under test: `shift`, `undefined`.

## Control Flow
- Lit expands 13 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- Preprocessor branches select cases for macros such as `GOOD_SHIFT`, allowing one source to cover multiple runtime scenarios.
- `CHECK` comments encode 5 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `env`, `rm`, `mkdir`.
- Sanitizer modes exercised: `shift`, `undefined`.
- Unsupported targets/features: `system-windows`, `ubsan-standalone-static`, `target={{.*openbsd.*}}`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.

## Test and Build Signals
- Primary signal is lit executing 13 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `rm -rf %t-dir && mkdir %t-dir`.
- FileCheck prefixes present: `CHECK1`, `CHECK_NOWARN`, `CHECK_WARN`, `CHECK2`, `CHECK3`, `CHECK_NOWARN-NOT`.
- Lit unsupported markers: `system-windows`, `ubsan-standalone-static`, `target={{.*openbsd.*}}`.
