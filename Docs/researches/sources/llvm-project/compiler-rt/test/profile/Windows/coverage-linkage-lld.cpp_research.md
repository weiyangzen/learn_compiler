# Research: sources/llvm-project/compiler-rt/test/profile/Windows/coverage-linkage-lld.cpp

## Purpose
Tests source-based coverage mapping and llvm-cov output for the language, control-flow, or linkage construct encoded in the filename.

## Important APIs and data structures
The file is intentionally small and uses compiler/lit substitutions as the primary API surface rather than declaring local data structures.

## Control flow
The lit script has 4 `RUN:` commands. It uses `%clang_profgen`, `%clang`, `FileCheck`, `llvm-nm`. The opening flow is: `%clang_profgen -fcoverage-mapping -ffunction-sections -fuse-ld=lld -Wl,-debug:symtab,-opt:noref %S/coverage-linkage.cpp -o %t; llvm-nm %t | FileCheck %s --check-prefix=NOGC; %clang_profgen -fcoverage-mapping -ffunction-sections -fuse-ld=lld -Wl,-debug:symtab,-opt:ref %S/coverage-linkage.cpp -o %t; llvm-nm %t | FileCheck %s --check-prefix=GC`.

## Dependencies
Lit substitutions/macros include `%S`, `%clang_profgen`, `%s`, `%t`. Platform/tooling dependencies called out by the file include LLD, Windows runtime. Local lit annotations: `// REQUIRES: lld-available`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. `FileCheck` prefixes used as integration contracts include `NOGC`.

## Risks
Has explicit `REQUIRES` constraints; running it outside those toolchain/platform features can produce false failures. Coverage tests are sensitive to source line numbers and formatting because `llvm-cov show` output is checked directly.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `GC-NOT`, `NOGC`. Directive lines such as `// REQUIRES: lld-available` further constrain expected results.
