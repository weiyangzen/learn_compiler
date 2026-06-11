# Research: sources/llvm-project/clang/test/Parser/ext-int.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/ext-int.cpp`
- Purpose: malformed `_BitInt` parser recovery test.
- Key details: broken spellings `_BitInt(32}`, `_BitInt(32* )`, and `_BitInt{32}` each expect structured delimiter/type-specifier diagnostics.
- Integration/risk/study notes: covers a newer type syntax with strong delimiter matching requirements.
