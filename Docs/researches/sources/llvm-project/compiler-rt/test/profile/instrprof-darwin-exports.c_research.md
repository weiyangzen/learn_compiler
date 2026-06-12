# Research: sources/llvm-project/compiler-rt/test/profile/instrprof-darwin-exports.c

## Purpose
Checks Darwin-specific profile instrumentation interactions with linker options, symbol exports, dead stripping, and coverage/profile sections.

## Important APIs and data structures
Test symbols include `main`.

## Control flow
The lit script has 14 `RUN:` commands. It uses `%clang_profgen`, `%clang_pgogen`, `%clang`, `count`, `diff`. The opening flow is: `echo "_main" > %t.exports; %clang_pgogen -Werror -Wl,-exported_symbols_list,%t.exports -Wl,-w -o %t %s 2>&1 | tee %t.log; %clang_profgen -Werror -fcoverage-mapping -Wl,-exported_symbols_list,%t.exports -Wl,-w -o %t %s 2>&1 | tee -a %t.log; cat %t.log | count 0`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures.

## Dependencies
Lit substitutions/macros include `%clang`, `%clang_pgogen`, `%clang_profgen`, `%s`, `%t`. Platform/tooling dependencies called out by the file include Darwin linker/runtime. Local lit annotations: `// REQUIRES: osx-ld64-live_support`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case.

## Risks
Has explicit `REQUIRES` constraints; running it outside those toolchain/platform features can produce false failures.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Directive lines such as `// REQUIRES: osx-ld64-live_support` further constrain expected results.
