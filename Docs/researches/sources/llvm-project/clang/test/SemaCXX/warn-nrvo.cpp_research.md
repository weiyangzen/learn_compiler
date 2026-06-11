# Research: sources/llvm-project/clang/test/SemaCXX/warn-nrvo.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-nrvo.cpp`
Purpose: tests `-Wnrvo` when named return value optimization is missed. Important cases include multiple return objects, templates with deduced return type, `if constexpr`, and known issue comments linked to missed optimizations; integration is return-slot/copy-elision analysis, with study value in documenting current Clang limitations.
