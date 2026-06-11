# Research: sources/llvm-project/clang/test/CodeGen/attr-error.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-error.c`
Purpose: verifies the `error("...")` function attribute lowers to LLVM’s `"dontcall-error"` function attribute and that call sites carry `!srcloc`. Important symbols are `foo`, `bar`, `[[ATTR]]`, and `[[SRCLOC]]`. Integration is with diagnostic-oriented IR metadata rather than frontend diagnostics; study note is to compare this with the analogous warning test to see the shared lowering shape.
