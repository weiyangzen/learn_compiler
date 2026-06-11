# Research: sources/llvm-project/clang/test/CodeGen/excess-embed-data.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/excess-embed-data.c`
Purpose: checks C23 `#embed` excess data handling inside arrays and structs. `cases` uses `#embed __FILE__` in multiple initializers; integration role is constant synthesis and memcpy vs element-store selection, with risk around truncation/fill behavior.
