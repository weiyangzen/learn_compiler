# Research: sources/llvm-project/clang/test/OpenMP/tile_codegen_for_dependent.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/tile_codegen_for_dependent.cpp`
- Purpose: focused IR regression for the case where `#pragma omp for` depends on pre-init code emitted by a preceding `#pragma omp tile`.
- Important symbols/configuration: single `func(int start, int end, int step)` checks ordering of captured trip-count math (`DOTCAPTURE_EXPR_*`, `DOTNEW_STEP`) before `__kmpc_for_static_init_4u`; the comment says “file” but context clearly targets `tile`.
- Integration role: guards a sequencing dependency between loop-transformation lowering and OpenMP worksharing lowering; risk is silent miscompilation if pre-inits move below runtime scheduling setup. Study note: this is a good minimal specimen for understanding how tiled logical iteration space feeds `omp for`.
