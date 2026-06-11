# Research: sources/llvm-project/clang/test/CodeGenCXX/atomic-align.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/atomic-align.cpp`
- Purpose: Ensures `__atomic_load` uses inline atomic IR rather than a libcall when alignment guarantees are strong enough.
- Key points: `m`, `bm.f2`, and `std::__addressof(m)` all have effective 8-byte alignment for `AM`, so `load atomic` is expected in `load1`, `load2`, and `load3`. Study note: the main dependency is alignment knowledge surviving through member access and helper functions.
