# Research: sources/llvm-project/compiler-rt/test/profile/infinite_loop.c

## Purpose
Tests an instrumentation profiling runtime or compiler-driver behavior for the profile scenario encoded in this source file.

## Important APIs and data structures
Test symbols include `exit`, `foo`, `main`. Runtime/library APIs referenced include `exit`.

## Control flow
The lit script has 3 `RUN:` commands. It uses `%clang_pgogen`, `%clang`, `llvm-profdata`, `FileCheck`, `env`, `count`. The opening flow is: `%clang_pgogen  -O2 -o %t %s; env LLVM_PROFILE_FILE=%t.profraw %run %t; llvm-profdata show -function main -counts  %t.profraw| FileCheck  %s`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures. Profile output is steered through `LLVM_PROFILE_FILE`, often with `%m`, `%h`, `%p`, or directory patterns to exercise runtime path expansion and merging.

## Dependencies
Lit substitutions/macros include `%clang_pgogen`, `%run`, `%s`, `%t`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. `FileCheck` prefixes used as integration contracts include `CHECK`.

## Risks
The main risk is drift between compiler instrumentation output and the checked lit/FileCheck expectations.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `CHECK`, `CHECK-NEXT`.
