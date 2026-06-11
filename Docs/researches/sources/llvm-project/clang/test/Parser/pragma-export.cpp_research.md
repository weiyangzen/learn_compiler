# Research: sources/llvm-project/clang/test/Parser/pragma-export.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/pragma-export.cpp`
- Purpose: C++ version of `#pragma export` syntax checks.
- Key details: accepts `i`, rejects empty/missing argument forms, rejects `S::i`, and malformed overloaded function spellings.
- Integration/risk/study notes: highlights that qualified names are not accepted here.
