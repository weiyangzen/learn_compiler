# Research: sources/llvm-project/clang/test/PCH/pch-through3a.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-through3a.cpp`
Purpose: positive macro-compatibility case for a through-header PCH. It defines `AFOO 0`, includes `pch-through1.h`, and later consumption via `pch-through-use3a.cpp` must produce no diagnostics. Integration role is showing compatible macro state across through-header boundaries.
