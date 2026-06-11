# Research: sources/llvm-project/clang/test/CodeGen/union-init.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/union-init.c`
Purpose: stress test for nested union/struct constant initialization with self-referential addresses. Symbols `PyGC_Head`, `gc_generation`, `generations`, and `GEN_HEAD` exercise constant-expression lowering; risk is incorrect address folding inside nested aggregate initializers.
