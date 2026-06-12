# Research: sources/llvm-project/compiler-rt/test/profile/Posix/instrprof-visibility.cpp

## Purpose
Tests an instrumentation profiling runtime or compiler-driver behavior for the profile scenario encoded in this source file.

## Important APIs and data structures
Test symbols include `main`. Includes/imports visible in the file: `instrprof-visibility-kinds.inc`, `instrprof-visibility-kinds.inc`.

## Control flow
The lit script has 5 `RUN:` commands. It uses `%clangxx_profgen`, `%clang`, `llvm-profdata`, `llvm-cov`, `FileCheck`, `env`. The opening flow is: `%clangxx_profgen -fcoverage-mapping %S/Inputs/instrprof-visibility-helper.cpp -o %t %s; env LLVM_PROFILE_FILE=%t.profraw %run %t; llvm-profdata merge %t.profraw -o %t.profdata; llvm-profdata show --all-functions %t.profraw | FileCheck -allow-deprecated-dag-overlap %s --check-prefix=PROFILE`. The test uses `split-file` sections: `Check`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures. Profile output is steered through `LLVM_PROFILE_FILE`, often with `%m`, `%h`, `%p`, or directory patterns to exercise runtime path expansion and merging.

## Dependencies
C/C++ headers: `instrprof-visibility-kinds.inc`, `instrprof-visibility-kinds.inc`. Lit substitutions/macros include `%S`, `%clangxx_profgen`, `%run`, `%s`, `%t`. Platform/tooling dependencies called out by the file include POSIX runtime. Local lit annotations: `// XFAIL: target={{.*}}-aix{{.*}}`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. It feeds merged profile data into `llvm-cov` to validate source coverage output or coverage mapping symbols. `FileCheck` prefixes used as integration contracts include `CALL`, `N1`.

## Risks
Contains an `XFAIL` expectation, so the behavior is known to be unstable or unsupported for at least one configured target. Merge scenarios can hide regressions if profile filenames collide unexpectedly or if stale raw profiles remain in the temporary directory.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `CALL`, `COV-DAG`, `N1`, `PROFILE-DAG`. Directive lines such as `// XFAIL: target={{.*}}-aix{{.*}}` further constrain expected results.
