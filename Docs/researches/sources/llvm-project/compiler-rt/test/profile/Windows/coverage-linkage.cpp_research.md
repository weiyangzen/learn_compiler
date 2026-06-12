# Research: sources/llvm-project/compiler-rt/test/profile/Windows/coverage-linkage.cpp

## Purpose
Tests source-based coverage mapping and llvm-cov output for the language, control-flow, or linkage construct encoded in the filename.

## Important APIs and data structures
Test symbols include `discarded0`, `discarded1`, `external`, `weak`, `internal`, `main`. Runtime/library APIs referenced include `puts`. Includes/imports visible in the file: `stdio.h`.

## Control flow
The lit script has 6 `RUN:` commands. It uses `%clang_profgen`, `%clang`, `llvm-profdata`, `FileCheck`, `env`. The opening flow is: `%clang_profgen -fcoverage-mapping %s -o %t; env LLVM_PROFILE_FILE=%t.profraw %run %t; llvm-profdata show %t.profraw --all-functions | FileCheck %s; %clang_profgen -fcoverage-mapping -ffunction-sections %if target={{.*-windows-msvc.*}} %{ -Wl,-opt:ref %} %s -o %t`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures. Profile output is steered through `LLVM_PROFILE_FILE`, often with `%m`, `%h`, `%p`, or directory patterns to exercise runtime path expansion and merging.

## Dependencies
C/C++ headers: `stdio.h`. Lit substitutions/macros include `%clang_profgen`, `%if`, `%run`, `%s`, `%t`, `%{ -Wl,-opt:ref %}`. Platform/tooling dependencies called out by the file include Windows runtime.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. `FileCheck` prefixes used as integration contracts include `CHECK`.

## Risks
Coverage tests are sensitive to source line numbers and formatting because `llvm-cov show` output is checked directly.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `CHECK`, `CHECK-NEXT`.
