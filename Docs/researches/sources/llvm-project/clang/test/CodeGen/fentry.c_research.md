# Research: sources/llvm-project/clang/test/CodeGen/fentry.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fentry.c`
Purpose: checks `-pg -mfentry` adds `"fentry-call"="true"` only where instrumentation is allowed. Symbols `foo` and `no_instrument`; integration role is profiling/instrumentation attribute emission.
