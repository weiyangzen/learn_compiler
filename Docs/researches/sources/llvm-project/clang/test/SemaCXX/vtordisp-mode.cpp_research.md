# Research: sources/llvm-project/clang/test/SemaCXX/vtordisp-mode.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/vtordisp-mode.cpp`
Purpose: ABI-layout check for Microsoft `-vtordisp-mode` sizing behavior with virtual inheritance. Important symbols are `A`, `B`, `C` and the final `static_assert(sizeof(C) == ...)`; integration role is ABI-sensitive layout computation rather than plain semantic diagnostics. Study note: the test encodes vtordisp count indirectly through object size.
