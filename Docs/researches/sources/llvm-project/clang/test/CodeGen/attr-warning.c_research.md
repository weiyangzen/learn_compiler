# Research: sources/llvm-project/clang/test/CodeGen/attr-warning.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-warning.c`
Purpose: counterpart to `attr-error.c`, verifying `warning("...")` lowers to `"dontcall-warn"` plus `!srcloc` on the call. Symbols `foo`, `bar`, `[[ATTR]]`, and `[[SRCLOC]]` mirror the error case. Integration is diagnostic metadata generation rather than control flow changes.
