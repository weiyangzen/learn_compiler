# Research: sources/llvm-project/clang/test/PCH/unsafe-buffer-usage-pragma-pch-cross-files.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/unsafe-buffer-usage-pragma-pch-cross-files.cpp`
Purpose: similar cross-file unsafe-buffer suppression test, but the begin and end pragmas both surround the textual include inside the header/PCH itself. `foo()` warns, `bar()` in `header-2.h` is suppressed. Integration role is preserving pragma-region nesting around includes during serialization.
