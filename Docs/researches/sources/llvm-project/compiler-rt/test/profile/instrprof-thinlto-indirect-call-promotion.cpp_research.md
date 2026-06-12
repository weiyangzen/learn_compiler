# Research: sources/llvm-project/compiler-rt/test/profile/instrprof-thinlto-indirect-call-promotion.cpp

## Purpose
Validates profile filename/path selection behavior, including runtime overrides, directory creation, environment substitutions, or default-path reset semantics.

## Important APIs and data structures
Test symbols include `global_func`, `callee0`, `callee1`, `main`. Includes/imports visible in the file: `lib.h`, `lib.h`.

## Control flow
The lit script has 9 `RUN:` commands. It uses `%clangxx_pgogen`, `%clang`, `llvm-profdata`, `FileCheck`, `split-file`, `env`, `not`. The opening flow is: `rm -rf %t && split-file %s %t && cd %t; %clangxx_pgogen -fuse-ld=lld -O2 lib.cpp main.cpp -o main; env LLVM_PROFILE_FILE=main.profraw %run ./main; llvm-profdata merge main.profraw -o main.profdata`. The test uses `split-file` sections: `lib.h`, `lib.cpp`, `main.cpp`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures. Profile output is steered through `LLVM_PROFILE_FILE`, often with `%m`, `%h`, `%p`, or directory patterns to exercise runtime path expansion and merging.

## Dependencies
C/C++ headers: `lib.h`, `lib.h`. Lit substitutions/macros include `%clang`, `%clangxx_pgogen`, `%run`, `%s`, `%t`. Platform/tooling dependencies called out by the file include LLD, gold, Darwin linker/runtime, Windows runtime, Linux runtime. Local lit annotations: `// REQUIRES: windows || linux || darwin` `// REQUIRES: lld-available` `// UNSUPPORTED: ppc`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. `FileCheck` prefixes used as integration contracts include `BRANCH_WEIGHT1`, `DAG`, `ICP-IR`, `ICP-REMARK`, `MD`. Shared-library loading/linking is part of the contract, so exported symbols and loader search paths are integration points.

## Risks
Has explicit `REQUIRES` constraints; running it outside those toolchain/platform features can produce false failures. Has `UNSUPPORTED` exclusions that document target limitations. Merge scenarios can hide regressions if profile filenames collide unexpectedly or if stale raw profiles remain in the temporary directory.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `BRANCH_WEIGHT1`, `DAG`, `ICP-IR`, `ICP-REMARK`, `IMPORTS-DAG`, `MD`. Directive lines such as `// REQUIRES: windows || linux || darwin`, `// REQUIRES: lld-available`, `// UNSUPPORTED: ppc` further constrain expected results. Negative signals are intentional: failing commands, absence checks, or `CHECK-NOT` clauses are part of the regression coverage.
