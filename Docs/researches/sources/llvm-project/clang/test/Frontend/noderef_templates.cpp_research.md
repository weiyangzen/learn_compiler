# Research: sources/llvm-project/clang/test/Frontend/noderef_templates.cpp

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/noderef_templates.cpp`
Purpose: verifies `noderef` diagnostics propagate through template instantiation. The template `func(T NODEREF *a)` intentionally dereferences `a`, and call sites prove diagnostics remain attached per specialization.
