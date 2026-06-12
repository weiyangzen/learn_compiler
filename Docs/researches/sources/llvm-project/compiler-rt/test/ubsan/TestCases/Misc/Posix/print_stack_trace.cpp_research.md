# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Misc/Posix/print_stack_trace.cpp
## Purpose
Exercises POSIX-specific UBSan runtime integration such as stack traces, options, static linking, signals, or suppressions.

## Important APIs and Data Structures
- Functions/callbacks: `FooBarBaz`, `main`.
- Sanitizer/API surface under test: `undefined`.

## Control Flow
- Lit expands 2 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 2 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<sanitizer/common_interface_defs.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `env`, `rm`.
- Sanitizer modes exercised: `undefined`.
- Unsupported targets/features: `target={{.*-linux-.*}}`, `ubsan-tysan`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.

## Test and Build Signals
- Primary signal is lit executing 2 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -fsanitize=undefined -O0 %s -o %t && env UBSAN_OPTIONS=stack_trace_format=DEFAULT:fast_unwind_on_fatal=1 %run %t 2>&1 | FileCheck %s`.
- FileCheck prefixes present: `CHECK`.
- Lit unsupported markers: `target={{.*-linux-.*}}`, `ubsan-tysan`.
