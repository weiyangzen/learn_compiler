# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_default_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_default_messages.cpp`
Purpose: semantic coverage for `default(...)` on `parallel masked`, including OpenMP 5.0/5.1 differences. It validates accepted keywords (`none`, `shared`, and with `OMP51`, also `private`/`firstprivate`), duplicate clause rejection, and enforcement that variables like `argc`, `x`, and `y` be explicitly scoped under restrictive defaults. Integration role: checks directive-specific default-sharing policy; risk is version-gated rule changes.
