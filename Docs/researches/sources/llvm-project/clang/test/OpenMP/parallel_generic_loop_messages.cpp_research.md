# Research: sources/llvm-project/clang/test/OpenMP/parallel_generic_loop_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_generic_loop_messages.cpp`
Purpose: semantic diagnostics for `parallel loop` syntax, nesting, and clause legality. It exercises invalid region nesting (`barrier`, `masked`, `ordered`), duplicate/invalid clauses (`bind`, `collapse`, `num_threads`, `proc_bind`), and data-sharing/reduction/`lastprivate` restrictions, including template-instantiation diagnostics in `templ_test`. Study note: this file is a parser/Sema contract for `parallel loop`; risk is diagnostic churn when clause rules or wording change.
