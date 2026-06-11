# Research: sources/llvm-project/clang/test/SemaCXX/inherit.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/inherit.cpp`
Purpose: checks base-specifier legality: duplicate `virtual`, incomplete or non-class bases, unions as bases or derived types, duplicate direct bases through typedefs, and flexible-array-containing base classes. Symbols/config: classes `A`-`K`, unions `U1`/`U2`, typedef chain `G_copy*`, and struct `J` with flexible array. Dependencies/integration: straightforward inheritance semantic validation. Risks/study: `K : J` is a useful reminder that layout-invalid bases are rejected even if syntactically class-like.
