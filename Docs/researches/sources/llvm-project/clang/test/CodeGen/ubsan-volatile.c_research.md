# Research: sources/llvm-project/clang/test/CodeGen/ubsan-volatile.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-volatile.c`
Purpose: ensures volatile dereferences are not instrumented by UBSan null/alignment/object-size/vptr. `volatile_null_deref` is the entire case; the risk is sanitizers violating volatile semantics with inserted checks.
