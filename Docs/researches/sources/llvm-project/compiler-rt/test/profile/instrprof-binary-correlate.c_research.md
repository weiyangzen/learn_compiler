# Research: sources/llvm-project/compiler-rt/test/profile/instrprof-binary-correlate.c

## Purpose
Checks profile correlation through debug information or binary correlation data, comparing correlated profiles against normal instrumentation and validating diagnostic behavior.

## Important APIs and data structures
Runtime/library APIs referenced include `mkdir`.

## Control flow
The lit script has 40 `RUN:` commands. It uses `%clang`, `llvm-profdata`, `llvm-cov`, `env`, `count`, `diff`. The opening flow is: `%clang -o %t.normal -fprofile-instr-generate -fcoverage-mapping %S/Inputs/instrprof-debug-info-correlate-main.cpp %S/Inputs/instrprof-debug-info-correlate-foo.cpp; env LLVM_PROFILE_FILE=%t.profraw %run %t.normal; llvm-profdata merge -o %t.normal.profdata %t.profraw; llvm-cov report --instr-profile=%t.normal.profdata %t.normal > %t.normal.report`. Profile output is steered through `LLVM_PROFILE_FILE`, often with `%m`, `%h`, `%p`, or directory patterns to exercise runtime path expansion and merging.

## Dependencies
Lit substitutions/macros include `%S`, `%clang`, `%m`, `%run`, `%t`. Platform/tooling dependencies called out by the file include Darwin linker/runtime, Windows runtime, Linux runtime. Local lit annotations: `// REQUIRES: linux || windows || darwin` `// TODO: After adding support for binary ID, test binaries with different binary IDs.`.

## Integration points
The file integrates with the compiler-rt profile lit suite as a standalone test or platform-specific test case. It feeds raw profiles into `llvm-profdata` for merge/show validation. It feeds merged profile data into `llvm-cov` to validate source coverage output or coverage mapping symbols.

## Risks
Has explicit `REQUIRES` constraints; running it outside those toolchain/platform features can produce false failures. Local `FIXME`/`TODO` comments indicate incomplete coverage or an accepted limitation in current behavior. Debug-info correlation depends on stable DWARF/binary metadata and can be affected by optimizer or debug-info emission changes. Merge scenarios can hide regressions if profile filenames collide unexpectedly or if stale raw profiles remain in the temporary directory.

## Test/build signals
Build/test signals come from the listed `RUN:` pipeline: compile or assemble the source, execute with profile environment settings, merge/show the profile, and compare output with FileCheck or shell predicates as applicable. Directive lines such as `// REQUIRES: linux || windows || darwin`, `// TODO: After adding support for binary ID, test binaries with different binary IDs.` further constrain expected results.
