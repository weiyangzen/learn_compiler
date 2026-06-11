# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_proc_bind_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_proc_bind_messages.cpp`
Purpose: diagnostics for `proc_bind(...)` on `parallel masked`, with OpenMP 5.0 vs 5.1 accepted keywords (`primary` added in 5.1). It checks parsing, duplicate clause rejection, and simple valid nesting of `master`, `close`, and `spread`. Integration role: version-gated Sema test for affinity policy parsing; risk is rule-set drift across OpenMP versions.
