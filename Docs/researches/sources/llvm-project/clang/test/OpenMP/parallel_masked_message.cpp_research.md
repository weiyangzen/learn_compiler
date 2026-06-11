# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_message.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_message.cpp`
Purpose: general syntax/semantic smoke test for `parallel masked`, including top-level misuse, unexpected clauses like `nowait`, ignored trailing tokens, statement requirements, control-flow restrictions (`break`, `continue`, `goto`, `return`), and `default(none)` scoping. It also checks `filter(tid)` parsing and that nested labels cannot be jumped across region boundaries. Study note: this file acts as a broad negative test for directive placement and structured-block rules; risk is that many unrelated diagnostics make it sensitive to parser recovery changes.
