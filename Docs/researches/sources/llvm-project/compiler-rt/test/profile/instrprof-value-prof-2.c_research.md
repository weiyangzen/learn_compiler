# Research: sources/llvm-project/compiler-rt/test/profile/instrprof-value-prof-2.c

## Purpose
Exercises instrumentation profiling paths that collect, merge, or display value-profile data such as indirect-call targets or vtable targets.

## Important APIs and data structures
Test symbols include `__llvm_profile_set_num_value_sites`, `__llvm_profile_instrument_target`, `callee1`, `callee2`, `caller_without_value_site1`, `caller_with_value_site_never_called1`, `caller_with_vp1`, `caller_with_value_site_never_called2`, `caller_without_value_site2`, `caller_with_vp2`, `main`, `__llvm_profile_iterate_data`, .... Runtime/library APIs referenced include `__llvm_profile_data`, `__llvm_profile_begin_data`, `__llvm_profile_end_data`, `__llvm_profile_set_num_value_sites`, `__llvm_profile_iterate_data`, `__llvm_profile_instrument_target`. Includes/imports visible in the file: `stdint.h`, `stdio.h`, `stdlib.h`. Named structs/classes in the fixture include `__llvm_profile_data`.

## Control flow
The lit script has 10 `RUN:` commands. It uses `%clang_profgen`, `%clang`, `llvm-profdata`, `FileCheck`, `env`. The opening flow is: `%clang_profgen -mllvm -enable-value-profiling -O2 -o %t %s; env LLVM_PROFILE_FILE=%t.profraw %run %t; llvm-profdata merge -o %t.profdata %t.profraw; llvm-profdata show --all-functions -ic-targets  %t.profdata > %t.out`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures. Profile output is steered through `LLVM_PROFILE_FILE`, often with `%m`, `%h`, `%p`, or directory patterns to exercise runtime path expansion and merging.

## Dependencies
C/C++ headers: `stdint.h`, `stdio.h`, `stdlib.h`. Lit substitutions/macros include `%clang_profgen`, `%run`, `%s`, `%t`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. `FileCheck` prefixes used as integration contracts include `CHECK`, `CHECK-1-LABEL`, `CHECK-2-LABEL`, `CHECK-3-LABEL`, `CHECK-4-LABEL`, `CHECK-5-LABEL`, `CHECK-6-LABEL`.

## Risks
Merge scenarios can hide regressions if profile filenames collide unexpectedly or if stale raw profiles remain in the temporary directory.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `CHECK`, `CHECK-1-LABEL`, `CHECK-1-NEXT`, `CHECK-2-LABEL`, `CHECK-2-NEXT`, `CHECK-3-LABEL`, `CHECK-3-NEXT`, `CHECK-4-LABEL`, `CHECK-4-NEXT`, `CHECK-5-LABEL`, `CHECK-5-NEXT`, `CHECK-6-LABEL`, `CHECK-6-NEXT`.
