# Research: sources/llvm-project/compiler-rt/test/profile/coverage-inline.cpp

## Purpose
Tests source-based coverage mapping and llvm-cov output for the language, control-flow, or linkage construct encoded in the filename.

## Important APIs and data structures
Test symbols include `puts`, `inline_wrapper`, `foo`, `main`. Runtime/library APIs referenced include `puts`.

## Control flow
The lit script has 10 `RUN:` commands. It uses `%clang_profgen`, `%clang`, `llvm-profdata`, `FileCheck`, `env`. The opening flow is: `%clang_profgen -g -fcoverage-mapping -c -o %t1.o %s -DOBJECT_1; %clang_profgen -g -fcoverage-mapping -c -o %t2.o %s; %clang_profgen -g -fcoverage-mapping %t1.o %t2.o -o %t.exe; env LLVM_PROFILE_FILE=%t.profraw %run %t.exe`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures. Profile output is steered through `LLVM_PROFILE_FILE`, often with `%m`, `%h`, `%p`, or directory patterns to exercise runtime path expansion and merging.

## Dependencies
Lit substitutions/macros include `%clang_profgen`, `%run`, `%s`, `%t`, `%t1`, `%t2`. Local lit annotations: `// XFAIL: target={{.*}}-aix{{.*}}`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. `FileCheck` prefixes used as integration contracts include `CHECK`.

## Risks
Contains an `XFAIL` expectation, so the behavior is known to be unstable or unsupported for at least one configured target. Coverage tests are sensitive to source line numbers and formatting because `llvm-cov show` output is checked directly.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `CHECK`, `CHECK-NEXT`. Directive lines such as `// XFAIL: target={{.*}}-aix{{.*}}` further constrain expected results.
