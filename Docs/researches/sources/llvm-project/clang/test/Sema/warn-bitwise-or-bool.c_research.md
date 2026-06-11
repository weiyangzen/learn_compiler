# Research: sources/llvm-project/clang/test/Sema/warn-bitwise-or-bool.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-bitwise-or-bool.c`
- Purpose: sibling to the `&` test, covering boolean misuse diagnostics for bitwise `|` and fix-its to `||`.
- Important symbols: same `boolean`, helpers, macros `FOO`, `MY_OR`, `My_BITOR`, and sink/control-flow examples.
- Dependencies/integration: same warning-group matrix as the `&` file, across C and C++.
- Risks/study notes: useful for comparing heuristic symmetry with `warn-bitwise-and-bool.c`; alternate tokens in C++ are intentionally exempt.
