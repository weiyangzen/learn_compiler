# Research: sources/llvm-project/clang/test/CodeGenCXX/destructors.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/destructors.cpp`
Purpose: major destructor lowering suite covering aliases between D1/D2, EH cleanups, base/member teardown order, vbase teardown, deleting destructors, array destruction loops, lifetime-end placement, final-destructor vtable stores, and assorted regressions. Important namespaces are `PR7526`, `test0`..`test11`, `final_dtor`; checks are split across C++03/C++11 and multiple prefixes. Study note: this is one of the best reference files for Itanium destructor entry points and cleanup generation strategy.
