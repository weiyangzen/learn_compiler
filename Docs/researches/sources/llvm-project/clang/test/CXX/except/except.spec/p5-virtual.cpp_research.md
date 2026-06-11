# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p5-virtual.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p5-virtual.cpp`
- Virtual override compatibility matrix for dynamic specs and `noexcept`. `Base` defines permissive and restrictive cases; `Derived` shows legal narrowing and illegal relaxation, including inheritance-based thrown-type subsets.
- Important symbols are `f1`–`f16` for valid combinations and `g1`–`g10` for expected failures. Integration is virtual override sema; this is a canonical reference for “overrider must be no more throwing than base”.
