# Research: sources/llvm-project/compiler-rt/test/profile/instrprof-set-dir-mode.c

## Purpose
Validates profile filename/path selection behavior, including runtime overrides, directory creation, environment substitutions, or default-path reset semantics.

## Important APIs and data structures
Test symbols include `__llvm_profile_set_dir_mode`, `__llvm_profile_recursive_mkdir`, `test`, `main`, `__llvm_profile_get_dir_mode`, `strdup`. Runtime/library APIs referenced include `__llvm_profile_set_dir_mode`, `__llvm_profile_get_dir_mode`, `__llvm_profile_recursive_mkdir`, `stat`, `mkdir`, `printf`. Includes/imports visible in the file: `stdio.h`, `stdlib.h`, `string.h`, `sys/stat.h`. Named structs/classes in the fixture include `stat`.

## Control flow
The lit script has 3 `RUN:` commands. It uses `%clang_pgogen`, `%clang`. The opening flow is: `%clang_pgogen -o %t.bin %s -DTESTPATH=\"%t.dir\"; rm -rf %t.dir; %run %t.bin`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures.

## Dependencies
C/C++ headers: `stdio.h`, `stdlib.h`, `string.h`, `sys/stat.h`. Lit substitutions/macros include `%clang_pgogen`, `%run`, `%s`, `%t`. Platform/tooling dependencies called out by the file include Windows runtime. Local lit annotations: `// UNSUPPORTED: target={{.*windows.*}}`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case.

## Risks
Has `UNSUPPORTED` exclusions that document target limitations.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Directive lines such as `// UNSUPPORTED: target={{.*windows.*}}` further constrain expected results.
