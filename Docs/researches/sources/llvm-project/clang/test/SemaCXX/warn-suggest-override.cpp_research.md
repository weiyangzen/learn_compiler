# Research: sources/llvm-project/clang/test/SemaCXX/warn-suggest-override.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-suggest-override.cpp`
Purpose: general `-Wsuggest-override` coverage for ordinary virtual overrides plus a related final-destructor warning. Important symbols are `C/D/E/F/G`, with `G` combining `final` use and the “class cannot be inherited from” diagnostic; integration is override detection and diagnostic interaction between warning groups.
