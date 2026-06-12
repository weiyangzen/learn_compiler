# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Misc/local_bounds.cpp
## Purpose
Exercises a miscellaneous UBSan check or runtime facility, covering diagnostics outside the integer, pointer, and type-check subdirectories.

## Important APIs and Data Structures
- Functions/callbacks: `main`, `init`.
- Types/classes/enums: `S`.
- Special builtins/attributes/language features: `__attribute__((noinline))`, `__attribute__((noinline, no_sanitize("memory", "address", "hwaddress"))`.
- Sanitizer/API surface under test: `local-bounds`, `recover:local-bounds`.

## Control Flow
- Lit expands 5 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.
- `CHECK` comments encode 2 expected diagnostic fragment(s), including source locations, runtime category text, summaries, or absence checks.

## Dependencies
- C/C++ includes: `<cstdlib>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `FileCheck`, `not`.
- Sanitizer modes exercised: `local-bounds`, `recover:local-bounds`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- Connects to UBSan/XRay summary or final reporting paths, not just the immediate diagnostic emission.
- FileCheck patterns are the contract with the broader LLVM test harness and encode exact wording, categories, and sometimes source columns.

## Risks
- Diagnostic wording and category text are part of the test contract; runtime message changes require coordinated FileCheck updates.
- Optimization-level coverage means changes in frontend lowering or optimizer assumptions may alter whether instrumentation remains observable.

## Test and Build Signals
- Primary signal is lit executing 5 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -fsanitize=local-bounds %s -O3 -o %t && %run %t 1`.
- FileCheck prefixes present: `CHECK`.
