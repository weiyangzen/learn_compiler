# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_thread_limit_messages.cpp

Source group: `group-005963-f9330ef1ecf0`
Grouped report: `Docs/researches/groups/group-005963-f9330ef1ecf0_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_thread_limit_messages.cpp`
Purpose: the non-`simd` companion to the prior `thread_limit` diagnostics, targeting `#pragma omp target teams distribute parallel for`.

Important symbols/configuration: same structure as the simd variant: template `tmain<T,C>`, dummy `foo`, boolean helper, incomplete `S1`, and arithmetic/pointer expressions to force acceptance and rejection paths. Warning strings differ because the directive spelling lacks `simd`.

Dependencies/integration role: checks parser recovery, type enforcement, positivity constraints, and duplicate-clause rejection specifically for the `target teams distribute parallel for` combined directive.

Risks/study notes: most coverage mirrors the simd file, but keeping both matters because Clang diagnostics include the full directive spelling, and different directive combinations can diverge in parser tables or Sema entry points.
