# Research: sources/llvm-project/clang/unittests/Frontend/SearchPathTest.cpp

Source group: `group-006124-103b92240206`
Grouped report: `Docs/researches/groups/group-006124-103b92240206_research.md`

## `sources/llvm-project/clang/unittests/Frontend/SearchPathTest.cpp`
- Purpose: verifies final header search path ordering produced from cc1 include-path flags.
- Important symbols: `SearchPathTest` fixture, `makeHeaderSearchFromCC1Args`, expected ordered vector of directories.
- Dependencies: `CompilerInvocation::CreateFromArgs`, `HeaderSearch`, `ApplyHeaderSearchOptions`, `TargetInfo`, in-memory directory creation, LLVM option arg lists.
- Integration role: captures subtle precedence rules across `-I`, `-F`, `-isystem`, `-internal-*`, `-idirafter`, `-iwithprefix*`, etc.
- Risks/study notes: comments explicitly note that user/system/internal conceptual groups do not map 1:1 to `IncludeDirGroup`; ordering is part of behavior compatibility.
