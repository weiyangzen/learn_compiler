# Research: sources/llvm-project/clang/test/Parser/p10-vector-bool-128.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/p10-vector-bool-128.c`
- Purpose: positive parse test for Power10 `vector bool __int128` spellings.
- Key details: covers both `__vector` and bare `vector`, with and without explicit `__bool`, under targets/features that support the type.
- Integration/risk/study notes: target-specific type spelling acceptance.
