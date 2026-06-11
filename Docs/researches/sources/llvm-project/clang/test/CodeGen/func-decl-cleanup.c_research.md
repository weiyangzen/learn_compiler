# Research: sources/llvm-project/clang/test/CodeGen/func-decl-cleanup.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/func-decl-cleanup.c`
Purpose: minimal non-crash regression around typedef’d function types and tentative declarations. Symbols are typedef `fn_t`, declarations `a` and `b`, and the definition of `b()`. There are no `FileCheck` assertions, so the integration role is simply “emit LLVM without cleanup-state corruption.” Study note: the visible concern is declaration bookkeeping, not runtime semantics.
