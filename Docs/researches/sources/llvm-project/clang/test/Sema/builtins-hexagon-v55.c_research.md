# Research: sources/llvm-project/clang/test/Sema/builtins-hexagon-v55.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-hexagon-v55.c`
Purpose: negative feature-gating test for Hexagon builtins introduced after v55. `builtin_needs_v60`, `builtin_needs_v62`, and `builtin_needs_v65` are conditionally compiled with macros to assert specific “needs target feature” errors when the CPU is `hexagonv55`. Dependencies/config: `hexagon-registered-target`, `-target-cpu hexagonv55`, and macro-controlled variants. Study note: this is a minimal target-feature matrix slice, focused only on availability diagnostics.
