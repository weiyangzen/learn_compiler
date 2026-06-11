# Research: sources/llvm-project/clang/test/PCH/pch-through3b.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-through3b.cpp`
Purpose: warning-path companion to `pch-through3a.cpp`, validating macro mismatch diagnostics when consuming a through-header PCH. The visible symbols are just `AFOO` and whatever `pch-through-use3b.cpp` contributes; `FileCheck` expects warnings for both `AFOO` and `BFOO`. Risk is incomplete macro comparison for through-header PCHs.
