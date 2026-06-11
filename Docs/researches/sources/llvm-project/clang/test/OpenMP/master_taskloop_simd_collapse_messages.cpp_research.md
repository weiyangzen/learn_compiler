# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_collapse_messages.cpp

Source group: `group-005880-bfcd4f7292d4`
Grouped report: `Docs/researches/groups/group-005880-bfcd4f7292d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_collapse_messages.cpp`
- Purpose: parser/semantic test for `collapse(...)` on `master taskloop simd`, including template-dependent constant expressions.
- Important symbols/configuration: template `tmain` and `main` cover missing parens, non-constant or non-positive arguments, duplicate `collapse`, extra tokens, invalid identifiers, and the requirement that the following statement provide exactly the declared number of nested `for` loops.
- Dependencies/integration role: specializes collapse checking for the combined taskloop+SIMD directive. Study notes/risk: dependent constant-expression cases and “expected N loops” diagnostics are good indicators of whether semantic analysis still delays evaluation correctly.
