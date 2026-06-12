# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Pointer/align-assume-attribute-alloc_align-on-function-variable.cpp
## Purpose
Exercises UBSan alignment-assumption diagnostics emitted for attributes, builtins, OpenMP paths, summaries, or ignorelist behavior.

## Important APIs and Data Structures
- Functions/callbacks: `main`.
- Special builtins/attributes/language features: `__attribute__((alloc_align(2))`.
- Sanitizer/API surface under test: `alignment`.

## Control Flow
- Lit expands 8 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 3 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<stdlib.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `alignment`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Line-sensitive FileCheck expectations can break when statements or comments move.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.
- Plain `char` signedness and target integer widths can affect diagnostic spelling, so patterns often use regexes to remain portable.

## Test and Build Signals
- Primary signal is lit executing 8 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clang   -x c   -fsanitize=alignment -O0 %s -o %t && %run %t 2>&1 | FileCheck %s --implicit-check-not=" assumption " --implicit-check-not="note:" --implicit-check-not="runtime error:"`.
- FileCheck prefixes present: `CHECK`.
