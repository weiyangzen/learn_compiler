# Research: sources/llvm-project/compiler-rt/test/profile/instrprof-basic.c

## Purpose
Provides a basic instrumentation profile generation/use regression test that compiles, runs, merges raw data, and checks profile-use metadata.

## Important APIs and data structures
Test symbols include `begin`, `end`, `main`. Runtime/library APIs referenced include `mkdir`.

## Control flow
The lit script has 47 `RUN:` commands. It uses `%clang_profgen`, `%clang_pgogen`, `%clang`, `llvm-profdata`, `FileCheck`, `env`, `not`, `count`. The opening flow is: `%clang_profgen -o %t -O3 %s; env LLVM_PROFILE_FILE=%t.profraw %run %t; llvm-profdata merge -o %t.profdata %t.profraw; llvm-profdata show --all-functions %t.profdata | FileCheck %s --check-prefix=PROFCNT`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures. Profile output is steered through `LLVM_PROFILE_FILE`, often with `%m`, `%h`, `%p`, or directory patterns to exercise runtime path expansion and merging.

## Dependencies
Lit substitutions/macros include `%clang_pgogen`, `%clang_profgen`, `%clang_profuse`, `%m`, `%run`, `%s`, `%t`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. `FileCheck` prefixes used as integration contracts include `COMMON`, `MERGE`, `ORIG`, `PD1`, `PD2`, `PGOMERGE`, `PROFCNT`.

## Risks
Merge scenarios can hide regressions if profile filenames collide unexpectedly or if stale raw profiles remain in the temporary directory.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `COMMON`, `MERGE`, `ORIG`, `PD1`, `PD2`, `PGOMERGE`, `PROFCNT`, `PROFCNT-DAG`. Negative signals are intentional: failing commands, absence checks, or `CHECK-NOT` clauses are part of the regression coverage.
