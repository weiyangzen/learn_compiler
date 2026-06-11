# Research: sources/llvm-project/clang/test/Index/targeted-cursor.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/targeted-cursor.c`
Purpose: companion to `targeted-annotation.c`, but for `-cursor-at`. Local symbols are `LocalVar1`/`LocalVar2`; `RUN` queries cursor positions in the main file and multiple headers, both normal and editing mode, expecting `TopVar`, `NestedVar1`, `PreambleVar`, field `z`, and struct `Vector` as precise results. Study note: this isolates cursor resolution from broad AST loading and again uses `-error-on-deserialized-decl` as a guardrail.
