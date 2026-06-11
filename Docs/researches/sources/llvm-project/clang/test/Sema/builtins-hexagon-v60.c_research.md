# Research: sources/llvm-project/clang/test/Sema/builtins-hexagon-v60.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-hexagon-v60.c`
Purpose: same Hexagon feature matrix one step forward: v60 builtin now allowed, v62/v65 still rejected. Configuration mirrors the v55 file but with `-target-cpu hexagonv60`. Integration role: together with sibling files, this forms monotonic coverage of builtin enablement by CPU level. Study note: the structure makes diffing feature thresholds straightforward.
