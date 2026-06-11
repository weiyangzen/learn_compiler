# Research: sources/llvm-project/clang/test/OpenMP/metadirective_otherwise.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_otherwise.cpp`
- Purpose: OpenMP 5.2 codegen test for `otherwise(...)` replacing deprecated `default(...)`.
- Important symbols/config: `func4` has one false-condition branch falling back to `otherwise(parallel)` and one true-condition branch with `otherwise()` ignored; `FileCheck` proves the first emits plain `parallel`, the second emits `parallel for`.
- Dependencies/integration/risk: version-gated via `-fopenmp-version=52 -DOMP52`. Good study case for confirming `otherwise()` can mean empty fallback and not merely alias `default()`.
