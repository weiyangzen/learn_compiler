# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_collapse_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_collapse_messages.cpp`
Purpose: diagnostics for `collapse(...)` on `parallel masked taskloop`. It checks parsing, positive integral constant-expression requirements, duplicate clauses, dependent/template expressions, required loop count after the directive, and errors when the following statement is not a canonical loop nest. Study note: this combines clause validation with loop-association counting, so failures can come from either constant evaluation or loop-structure analysis.
