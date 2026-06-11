# Research: sources/llvm-project/clang/test/OpenMP/taskwait_ast_print.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskwait_ast_print.cpp`
- Purpose: AST printer/PCH round-trip coverage for `taskwait`, `taskwait depend(...)`, and `taskwait ... nowait`.
- Important symbols/config: `tmain<T>` checks plain `taskwait` and `depend(in:a, argc)`; `ndmain<T>` adds `nowait` and multiple `depend` clauses; `main` uses `depend(out:a, argc)`. `CHECK` lines pin exact printed clause spelling and ordering.
- Integration/risk/study notes: this is printer-facing, not runtime-facing; it is useful for confirming that taskwait dependency clauses survive template instantiation and PCH serialization with no syntactic normalization surprises beyond spacing.
