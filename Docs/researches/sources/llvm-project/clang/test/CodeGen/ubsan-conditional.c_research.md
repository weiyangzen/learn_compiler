# Research: sources/llvm-project/clang/test/CodeGen/ubsan-conditional.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-conditional.c`
Purpose: ensures sanitized float divide-by-zero in a conditional expression preserves branch structure and does not eagerly evaluate the dead arm. Symbol `f` depends on global `_Bool b`; risk is aggressive folding or sanitizer insertion changing short-circuit semantics.
