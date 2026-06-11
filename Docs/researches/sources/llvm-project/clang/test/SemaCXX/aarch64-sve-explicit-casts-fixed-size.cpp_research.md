# Research: sources/llvm-project/clang/test/SemaCXX/aarch64-sve-explicit-casts-fixed-size.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/aarch64-sve-explicit-casts-fixed-size.cpp`
Positive test that explicit casts between fixed-size SVE vector-length-specific typedefs and scalable SVE vector types are accepted regardless of element type/width. The `CAST`/`TESTCASE` macros systematically cover float, int, and bool forms.
