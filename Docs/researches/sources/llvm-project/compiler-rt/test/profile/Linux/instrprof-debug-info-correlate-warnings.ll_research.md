# Research: sources/llvm-project/compiler-rt/test/profile/Linux/instrprof-debug-info-correlate-warnings.ll

## Purpose
Checks profile correlation through debug information or binary correlation data, comparing correlated profiles against normal instrumentation and validating diagnostic behavior.

## Important APIs and data structures
Test symbols include `main`, `no_name`, `no_cfg`, `no_counter`, `no_profc`, `llvm.instrprof.increment`. Runtime/library APIs referenced include `__llvm_profile_raw_version`, `__llvm_profile_filename`. The important data structures are LLVM IR globals, comdat/profile metadata records, debug-info metadata, and explicit `define`/`declare` blocks rather than C structs.

## Control flow
The lit script has 4 `RUN:` commands. It uses `%clang`, `llvm-profdata`, `FileCheck`, `split-file`, `not`. The opening flow is: `split-file %s %t; %clang %t/a.ll -o %t/a.out; llvm-profdata merge --debug-info=%t/a.out %t/a.proftext --max-debug-info-correlation-warnings=2 -o %t/a.profdata 2>&1 | FileCheck %s --implicit-check-not=warning --check-prefixes=CHECK,LIMIT; llvm-profdata merge --debug-info=%t/a.out %t/a.proftext --max-debug-info-correlation-warnings=0 -o %t/a.profdata 2>&1 | FileCheck %s --implicit-check-not=warning --check-prefixes=CHECK,NOLIMIT`. The test uses `split-file` sections: `a.proftext`, `a.c`, `gen`, `a.ll`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures.

## Dependencies
Lit substitutions/macros include `%clang`, `%s`, `%t`. Platform/tooling dependencies called out by the file include LLD, DWARF debug info, Linux runtime.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. `FileCheck` prefixes used as integration contracts include `CHECK`, `LIMIT`, `NOLIMIT`, `NOTE`.

## Risks
Debug-info correlation depends on stable DWARF/binary metadata and can be affected by optimizer or debug-info emission changes. Merge scenarios can hide regressions if profile filenames collide unexpectedly or if stale raw profiles remain in the temporary directory. The test reaches raw profile layout details; profile format changes require coordinated expectation updates.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `CHECK`, `LIMIT`, `NOLIMIT`, `NOTE`. Negative signals are intentional: failing commands, absence checks, or `CHECK-NOT` clauses are part of the regression coverage.
