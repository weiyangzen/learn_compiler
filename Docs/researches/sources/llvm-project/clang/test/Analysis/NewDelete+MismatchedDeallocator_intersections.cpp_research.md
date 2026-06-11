# Research: sources/llvm-project/clang/test/Analysis/NewDelete+MismatchedDeallocator_intersections.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDelete+MismatchedDeallocator_intersections.cpp`
Companion boundary test proving `cplusplus.NewDelete` plus `unix.MismatchedDeallocator` does not import `unix.Malloc` diagnostics. All cases misuse `malloc`/`free`, yet `expected-no-diagnostics` is required. This guards checker composability.
