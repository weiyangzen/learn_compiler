# Research: sources/llvm-project/clang/test/Index/index-many-logical-ops.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-many-logical-ops.c`
Equivalent stress test for deeply nested logical operators. `foo(int x)` returns a massive `x && x && ...` chain, and the check merely ensures indexing finishes and emits `foo`. This is a robustness/performance fixture rather than a semantic one.
