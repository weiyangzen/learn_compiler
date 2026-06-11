# Research: sources/llvm-project/clang/test/Analysis/Malloc+MismatchedDeallocator_intersections.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Malloc+MismatchedDeallocator_intersections.cpp`
Intersection test proving that enabling `unix.Malloc` plus `unix.MismatchedDeallocator` does not accidentally enable C++ `NewDelete` diagnostics. All operations are `new`/`delete` misuse cases, but the file expects no diagnostics. Its role is checker-boundary regression coverage.
