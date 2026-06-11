# Research: sources/llvm-project/clang/test/Frontend/windows-exceptions.cpp

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/windows-exceptions.cpp`
Purpose: target-matrix validation of exception models on Windows MSVC vs GNU triples. Study note: MSVC triples reject explicit `dwarf`/`seh`/`sjlj` selections in these cases, while GNU triples accept them.
