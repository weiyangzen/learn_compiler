# Research: sources/llvm-project/clang/test/OpenMP/Inputs/unterminated_declare_target_include.h

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/Inputs/unterminated_declare_target_include.h`
Purpose: negative parser input for included headers with an unterminated `#pragma omp declare target`. It declares `void zxy();` inside an open declare-target region and expects the end-of-file warning to point back to the opening pragma. Dependencies are only Clang’s `-verify`-style diagnostic matcher; integration role is as a reusable include fixture for higher-level tests. Risk/study note: this checks pragma stack recovery, not codegen.
