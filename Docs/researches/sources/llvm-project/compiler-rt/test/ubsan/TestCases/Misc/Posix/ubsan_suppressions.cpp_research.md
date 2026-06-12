# Research: sources/llvm-project/compiler-rt/test/ubsan/TestCases/Misc/Posix/ubsan_suppressions.cpp
## Purpose
Exercises POSIX-specific UBSan runtime integration such as stack traces, options, static linking, signals, or suppressions.

## Important APIs and Data Structures
- Functions/callbacks: `do_overflow`, `main`.
- Sanitizer/API surface under test: `integer`, `recover:integer`.

## Control Flow
- Lit expands 2 `RUN:` line(s) to compile and/or execute this file, usually piping stderr/stdout into FileCheck.
- `main` drives the test by constructing values that intentionally trigger or avoid the sanitizer condition, then exits according to recover/no-recover mode.

## Dependencies
- C/C++ includes: `<sanitizer/ubsan_interface.h>`, `<stdint.h>`.
- Lit/tooling dependencies: `%clangxx`, `%clang`, `%run`, `env`.
- Sanitizer modes exercised: `integer`, `recover:integer`.
- Required lit features: `can-symbolize`.
- Unsupported targets/features: `android`.

## Integration Points
- Integrates with the main UBSan lit suite through `%clang`/`%clangxx` substitutions from `lit.common.cfg.py` and runtime behavior controlled by `UBSAN_OPTIONS`.
- Connects to runtime suppression parsing and symbolization; function names and stack frames must remain stable enough for suppression matching.

## Risks
- Feature gating must stay accurate or lit may run the test on targets where ABI, platform, or runtime support is absent.
- Plain `char` signedness and target integer widths can affect diagnostic spelling, so patterns often use regexes to remain portable.

## Test and Build Signals
- Primary signal is lit executing 2 `RUN:` line(s); failure appears as a compile failure, wrong process exit status, or FileCheck mismatch.
- Representative command pattern: `%clangxx -fsanitize=integer -fsanitize-recover=integer -g0 %s -o %t`.
- Lit requires: `can-symbolize`.
- Lit unsupported markers: `android`.
