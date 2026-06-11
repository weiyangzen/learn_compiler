# Research: sources/llvm-project/clang/test/Index/targeted-file-refs.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/targeted-file-refs.c`
Purpose: targeted file-reference lookup for local vars, header vars, and struct fields under PCH use. Local symbol is `LocalVar`; `RUN` queries file refs at positions in this file and targeted headers, expecting declaration/reference ranges for `LocalVar`, `TopVar`-related field `x`, `NestedVar1`, and `PreambleVar`, while `-error-on-deserialized-decl` constrains extra loading. Study note: this exercises ref enumeration rather than token/cursor APIs.
