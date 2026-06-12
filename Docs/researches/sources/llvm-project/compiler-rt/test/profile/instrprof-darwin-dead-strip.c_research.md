# Research: sources/llvm-project/compiler-rt/test/profile/instrprof-darwin-dead-strip.c

## Purpose
Checks Darwin-specific profile instrumentation interactions with linker options, symbol exports, dead stripping, and coverage/profile sections.

## Important APIs and data structures
Test symbols include `foo`, `main`.

## Control flow
The lit script has 23 `RUN:` commands. It uses `%clang_profgen`, `%clang`, `llvm-profdata`, `llvm-cov`, `FileCheck`, `diff`. The opening flow is: `%clang_profgen=%t.profraw -fcoverage-mapping -mllvm -enable-name-compression=false -DCODE=1 -Wl,-dead_strip \; -Wl,-sectalign,__DATA,__llvm_prf_cnts,0x1000 -Wl,-sectalign,__DATA,__llvm_prf_data,0x1000 -Wl,-sectalign,__DATA,__llvm_prf_bits,0x1000 -o %t %s; %run %t; llvm-profdata merge -o %t.profdata %t.profraw`. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures.

## Dependencies
Lit substitutions/macros include `%clang_lto_profgen`, `%clang_profgen`, `%run`, `%s`, `%t`. Platform/tooling dependencies called out by the file include Darwin linker/runtime. Local lit annotations: `// REQUIRES: osx-ld64-live_support` `// REQUIRES: lto`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. It feeds merged profile data into `llvm-cov` to validate source coverage output or coverage mapping symbols. `FileCheck` prefixes used as integration contracts include `COV`, `PRF_CNTS`, `PRF_NAMES`, `PROF`.

## Risks
Has explicit `REQUIRES` constraints; running it outside those toolchain/platform features can produce false failures. Merge scenarios can hide regressions if profile filenames collide unexpectedly or if stale raw profiles remain in the temporary directory.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Important check prefixes present: `COV`, `NM-NOT`, `PRF_CNTS`, `PRF_CNTS-NEXT`, `PRF_NAMES`, `PRF_NAMES-NEXT`, `PROF`, `PROF-NEXT`. Directive lines such as `// REQUIRES: osx-ld64-live_support`, `// REQUIRES: lto` further constrain expected results.
