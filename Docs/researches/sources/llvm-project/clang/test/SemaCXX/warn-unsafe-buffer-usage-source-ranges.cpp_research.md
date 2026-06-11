# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-source-ranges.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-source-ranges.cpp`
Diagnostic UX test for `-fdiagnostics-print-source-range-info`: every pointer arithmetic or subscript expression checks the exact range reported for the unsafe operand. Important symbols are only `ptr` and `i`. Study note: it validates operand selection, not the existence of the warning itself.
