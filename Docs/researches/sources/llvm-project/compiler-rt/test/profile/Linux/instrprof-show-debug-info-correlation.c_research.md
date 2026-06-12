# Research: sources/llvm-project/compiler-rt/test/profile/Linux/instrprof-show-debug-info-correlation.c

## Purpose
Checks profile correlation through debug information or binary correlation data, comparing correlated profiles against normal instrumentation and validating diagnostic behavior.

## Important APIs and data structures
Test symbols include `a`, `b`, `main`.

## Control flow
The lit script has 5 `RUN:` commands. It uses `%clang_pgogen`, `%clang`, `llvm-profdata`, `FileCheck`, `not`. The opening flow is: `%clang_pgogen -o %t -g -mllvm --profile-correlate=debug-info -mllvm --disable-vp=true %s; llvm-profdata show --debug-info=%t --detailed-summary --show-prof-sym-list | FileCheck %s; llvm-profdata show --debug-info=%t --show-format=yaml | FileCheck %s --match-full-lines --check-prefix YAML; %clang_pgogen -o %t.no.dbg -mllvm --profile-correlate=debug-info -mllvm --disable-vp=true %s`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures.

## Dependencies
Lit substitutions/macros include `%clang_pgogen`, `%s`, `%t`. Platform/tooling dependencies called out by the file include Linux runtime.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. `FileCheck` prefixes used as integration contracts include `CHECK`, `FILE`, `HASH`, `NO-DBG`, `YAML`.

## Risks
Debug-info correlation depends on stable DWARF/binary metadata and can be affected by optimizer or debug-info emission changes.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `CHECK`, `CHECK-NEXT`, `FILE`, `HASH`, `NO-DBG`, `YAML`. Negative signals are intentional: failing commands, absence checks, or `CHECK-NOT` clauses are part of the regression coverage.
