# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_proc_bind_messages.cpp

Source group: `group-005954-e9adb40597ef`
Grouped report: `Docs/researches/groups/group-005954-e9adb40597ef_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_proc_bind_messages.cpp`
- Purpose: diagnostic test for `proc_bind` clause parsing and version-gated accepted keywords on this directive.
- Important symbols/config: template `tmain` and non-template `main` duplicate the same cases to verify behavior in both generic and concrete contexts. `omp50` accepts `master|close|spread`; `omp51` wording additionally allows `primary`.
- Dependencies: `%clang_cc1 -verify`, with both `-fopenmp` and `-fopenmp-simd`, plus explicit `-fopenmp-version=50` runs to split expected diagnostics by version.
- Integration role: guards parser recovery (`missing '('`, missing `')'`, empty clause), duplicate-clause rejection, invalid identifier rejection, and acceptance of legal forms including interaction with an enclosing `parallel proc_bind(close)`.
- Risks: mostly diagnostic-string brittleness, especially across spec version wording (`master` vs `primary`) and duplicate-clause phrasing.
- Study notes: this file is narrow by design; unlike the codegen test, it verifies syntax/semantic acceptance only, not runtime lowering.
